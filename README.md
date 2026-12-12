# oobgen

Generates curl-based out-of-band (OOB) command injection payloads for bug bounty testing.

Each payload makes an outbound HTTP request to a domain you control, such as an interactsh or Burp Collaborator host.

It only prints payloads. It makes no network requests and writes a file only when you use `-o`.

## Requirements

- Python 3

## Usage

```bash
python3 oobgen.py -d djxw9mvr.instances.httpworkbench.com
python3 oobgen.py -d djxw9mvr.instances.httpworkbench.com -o payloads.txt
python3 oobgen.py -d djxw9mvr.instances.httpworkbench.com --https --limit 20
```

## Options

| Flag | Description |
|------|-------------|
| `-d`, `--domain` | OOB host (required) |
| `-o`, `--out` | Also write payloads to a file |
| `--https` | Include `https://` variants |
| `--limit` | Maximum number of payloads (0 = all) |

## Disclaimer

Use only on targets you are authorized to test, within the program's scope.