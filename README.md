# rattle-scrypt

RFC 7914 `scrypt` memory-hard KDF (`Salsa20/8`, `BlockMix`, `ROMix`, `PBKDF2-SHA256`, RFC 7914 §12 verified) — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_scrypt`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_scrypt_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
