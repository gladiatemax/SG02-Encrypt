# sg02-encrypt

Cifratura a soglia **SG02** (TDH2, Shoup–Gennaro 2002) sul gruppo **Ed25519**, come binario compilato. La crittografia è interamente quella di [thetacrypt](https://github.com/cryptobern/thetacrypt), usato come libreria: questo programma legge la configurazione, chiama `ThresholdCipher::encrypt` e verifica il risultato.

Produce crittogrammi identici nel formato a quelli di `thetacli enc`, quindi decifrabili dalla catena esistente: decifrature parziali sulle Nitrokey 3 (`theta-app`) e aggregazione sul nodo centrale (TCN). Usa solo la chiave pubblica e non tocca alcun segreto.

## Uso

```sh
export TCN_SG02_PUBKEY=/var/db/tcn/sg02/pub/Sg02-Ed25519_<key_id>.pub
export TCN_SG02_LABEL=blocco-0001

sg02-encrypt < blocco.tar > blocco.tar.sg02
```

| Variabile | Obbligatoria | Significato |
|---|---|---|
| `TCN_SG02_PUBKEY` | sì | Percorso del file `.pub` prodotto da `thetacli keygen` (sottodirectory `pub/`). |
| `TCN_SG02_LABEL` | sì, non vuota | Label legata al crittogramma. Si usano i **byte esatti** della variabile, senza conversioni di codifica. La label entra nella prova di validità del crittogramma: chi decifra la ritrova nel crittogramma e non può alterarla senza invalidarlo. Se cambia fra un blocco e l'altro, va reimpostata a ogni invocazione. |

Il plaintext si legge da **stdin**, il crittogramma (DER) si scrive su **stdout**. Su **stderr** va una riga di riepilogo in caso di successo, o il messaggio d'errore.

Il programma rifiuta stdin e stdout collegati a un terminale, un plaintext vuoto e chiavi di schema o gruppo diversi da SG02-Ed25519. Su un altro gruppo `theta-app` non saprebbe decifrare.

### Codici d'uscita

| Codice | Significato |
|---|---|
| 0 | Crittogramma scritto su stdout. |
| 1 | Errore interno: cifratura o autoverifica fallita. |
| 2 | Configurazione mancante o non valida (variabili, stdin/stdout, plaintext vuoto). |
| 3 | Chiave pubblica illeggibile, malformata, o di schema/gruppo errato. |
| 4 | Errore di I/O su stdin o stdout. |

**Lo stdout è un crittogramma solo se il codice d'uscita è 0.** In caso di errore va scartato. Il parser ASN.1 di thetacrypt, quando una chiave è malformata, scrive diagnostica su stdout e non su stderr: un chiamante che salva stdout su file deve rimuovere il file se il processo non termina con 0. Per esempio:

```sh
sg02-encrypt < in > out.tmp && mv out.tmp out || rm -f out.tmp
```

**Memoria esaurita.** Se la memoria finisce durante la lettura di stdin, il programma esce con 4. Se finisce durante la cifratura, il processo viene terminato da un abort (codice 134), oppure dal sistema con SIGKILL (codice 137): in Rust un'allocazione fallita non si può intercettare. In entrambi i casi stdout resta vuoto, perché il crittogramma viene scritto solo alla fine, e il codice d'uscita non è 0: lo schema qui sopra lo gestisce senza modifiche.

### Autoverifica

Prima di emettere un solo byte, il programma rilegge il crittogramma serializzato e controlla tre cose: label e key id coincidono con quelli richiesti, e la prova di validità (e, f) supera `verify_ciphertext`, la stessa verifica eseguita da chi decifra. Un crittogramma che esce con codice 0 è quindi ben formato rispetto alla chiave pubblica.

### Limiti

- **Tutto in memoria.** thetacrypt cifra il plaintext con un'unica operazione ChaCha20-Poly1305 e lo serializza in più copie, quindi il picco di memoria è di **circa tre volte** la dimensione del blocco (misurato: 635 MiB per un blocco da 200 MiB). Il programma libera il plaintext subito dopo la cifratura, prima della serializzazione. Il formato non prevede cifratura a stream; cambiarlo renderebbe i crittogrammi incompatibili con la decifratura esistente.
- La lettura di stdin non ha un limite di dimensione: lo stabilisce il chiamante.

## Compilazione

### Requisiti

| Requisito | Perché |
|---|---|
| Rust ≥ 1.88 | `rust-toolchain.toml` fissa la 1.88.0, la toolchain con cui è stato compilato `thetacli` nel sistema di riferimento; con rustup viene selezionata automaticamente. Nessuna dipendenza del `Cargo.lock` richiede una versione più recente. La build è stata provata anche con Rust 1.97. |
| `protoc` (Protocol Buffers) nel `PATH`, o la variabile `PROTOC` | Lo script di build di `theta_proto`, dipendenza di `theta_schemes`, genera codice Rust dai file `.proto` a ogni compilazione. Su FreeBSD: `pkg install protobuf`. |
| Compilatore C, `m4`, GNU make | `rug` → `gmp-mpfr-sys` compila GMP e MPFR dai sorgenti. Su FreeBSD: `pkg install gmake m4`. |

In alternativa a compilare GMP e MPFR si possono usare quelle di sistema, cosa in genere necessaria in **cross-compilazione**, dove la build dai sorgenti di `gmp-mpfr-sys` spesso non riesce:

```sh
pkg install gmp mpfr          # sul sistema di destinazione / nel sysroot
cargo build --release --locked --features system-gmp
```

La feature `system-gmp` attiva `use-system-libs` di `gmp-mpfr-sys`. Non è stata provata in questo ambiente.

### Build

```sh
git clone <url di questo repository>
cd sg02-encrypt
cargo build --release --locked
# binario: target/release/sg02-encrypt
```

`--locked` impone le versioni esatte del `Cargo.lock`, che fa parte del repository. La build scarica le dipendenze da crates.io e thetacrypt da github.com. Per una build senza accesso alla rete:

```sh
cargo vendor --locked vendor    # su una macchina con rete
```

`cargo vendor` stampa una sezione `[source]` da aggiungere in fondo a `.cargo/config.toml`. Da quel momento la build usa solo la directory `vendor/`.

### Avvisi del compilatore

La build non produce avvisi. thetacrypt è una dipendenza git, quindi cargo la compila con `--cap-lints allow`: i suoi avvisi, e due lint che le toolchain successive alla 1.88 trasformano in errori (`dangerous_implicit_autorefs` in `mcore`, `legacy_derive_helpers` in `theta_schemes`), non vengono mostrati. Si tratta di diagnostica: il codice compilato è identico. Gli avvisi di `sg02-encrypt` restano attivi.

`legacy_derive_helpers` segnala un costrutto che una versione futura di Rust rifiuterà del tutto. `.cargo/config.toml` disattiva la nota di future incompatibilità stampata a ogni build. Il limite è noto: con una toolchain che rifiuta quel costrutto, `theta_schemes` va corretto a monte, spostando `#[rasn(enumerated)]` dopo `#[derive(AsnType)]` in `groups/group.rs`.

## Sorgente di thetacrypt

thetacrypt viene scaricato da cargo dal repository originale, [cryptobern/thetacrypt](https://github.com/cryptobern/thetacrypt), al commit `b77492ea915edf45ba24e07576cc692f36cb41fa`. Il commit è fissato in `Cargo.toml` e in `Cargo.lock`, e il codice non è modificato. Licenza: Apache 2.0.

Del workspace thetacrypt si compilano solo `theta_schemes` e le sue dipendenze (`theta_proto`, `theta_derive`, `mcore`). Rete, orchestrazione e servizio gRPC restano fuori, anche se `theta_proto` porta comunque con sé `tonic` e `prost`.

Chi decifra (il nodo centrale) usa una versione di thetacrypt con modifiche locali alla prova delle decifrature parziali (`h2`), per allinearla al firmware della Nitrokey 3. Quelle modifiche aggiungono un metodo di serializzazione dei punti e cambiano solo `h2`. Non toccano nulla di ciò che usa la cifratura: `encrypt`, `h1` e la serializzazione `to_bytes` sono identici. I crittogrammi prodotti con thetacrypt originale sono quindi decifrati dalla versione modificata.

## Test

```sh
cargo test --release --locked
```

I test d'integrazione sono in `tests/roundtrip.rs`. Ognuno lancia il binario come processo esterno, con la configurazione nelle variabili d'ambiente.

| Test | Cosa verifica |
|---|---|
| `roundtrip_with_any_k_shares` | Gruppo SG02-Ed25519 2-su-3, 10 kB cifrati dal binario; ogni coppia di share li decifra con thetacrypt (`partial_decrypt`, `verify_share`, `assemble`) |
| `label_bytes_are_preserved_exactly` | Una label con byte non UTF-8 arriva identica nel crittogramma |
| `ciphertexts_are_randomised` | Lo stesso plaintext cifrato due volte produce crittogrammi diversi |
| `tampered_ciphertext_is_rejected` | Con la label alterata, `verify_ciphertext` rifiuta il crittogramma |
| `missing_configuration` | Variabili mancanti o vuote e plaintext vuoto: codice 2 |
| `bad_public_keys` | Chiave assente o corrotta: codice 3 |
| `wrong_group_is_rejected` | Chiave SG02 su un gruppo diverso da Ed25519: codice 3 |

La compatibilità con le decifrature parziali calcolate dalla Nitrokey 3 non è coperta da questi test: va verificata con la catena del TCN.

## Che cosa fa la cifratura

Per riferimento, quello che esegue `Sg02ThresholdCipher::encrypt` di thetacrypt. Le formule sono in notazione additiva, con G il generatore, Ḡ il secondo generatore fissato nella chiave pubblica e Y la chiave pubblica di gruppo.

1. r ← Zq casuale; U = r·G; rY = r·Y.
2. K ← 32 byte casuali (via HKDF-SHA256); il messaggio viene cifrato con ChaCha20-Poly1305 sotto la chiave K, con nonce pari ai primi 12 byte della codifica non compressa di rY.
3. c_k = SHA-256(rY) ⊕ K.
4. s ← Zq casuale; W = s·G, W̄ = s·Ḡ, Ū = r·Ḡ.
5. e = H1(c_k, label, U, W, Ū, W̄), f = s + r·e mod q.

Crittogramma: (label, ctxt, U, Ū, e, f, c_k, key_id). La casualità viene da `OsRng`, cioè da `getrandom(2)` su FreeBSD.
