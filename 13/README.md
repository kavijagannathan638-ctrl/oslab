# Ex 13: File Organization Techniques

## Aim
To implement Sequential, Direct (Random), and Indexed file organization.

## Programs
| Technique | C File | Shell File |
|-----------|--------|------------|
| Sequential | sequential.c | sequential.sh |
| Direct (Random) | direct.c | direct.sh |
| Indexed | indexed.c | indexed.sh |

## Compilation and Execution
```bash
gcc sequential.c -o sequential && ./sequential
gcc direct.c -o direct && ./direct
gcc indexed.c -o indexed && ./indexed

chmod +x *.sh
./sequential.sh
./direct.sh
./indexed.sh
```

See `output.txt` for sample outputs.
