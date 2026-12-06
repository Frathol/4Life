# Bash Scripting Cheatsheet

Quick-reference patterns for automation, log triage, and defensive scripting.

---

## Script Boilerplate & Defensive Mode

```bash
#!/usr/bin/env bash
set -euo pipefail

# Validate required arguments
if [[ $# -lt 1 ]]; then
    echo "Usage: $0 <target_ip>" >&2
    exit 1
fi
target="$1"
```

---

## Arrays & String Manipulation

```bash
# Declare and iterate an array safely
targets=("192.168.56.10" "192.168.56.20" "192.168.56.30")
echo "Total targets: ${#targets[@]}"

for ip in "${targets[@]}"; do
    echo "Scanning: $ip"
done

# Exact character length & slicing (no echo trailing-newline trap)
str="HackTheBox"
echo "${#str}"          # Length: 10
echo "${str: -3}"       # Last 3 chars: Box (space before '-' is mandatory)
```

---

## Conditionals, Regex & File Checks

```bash
# Substring match (* must stay outside quotes)
[[ "$output" == *"$pattern"* ]] && echo "Matched"

# Regex validation (integer check)
if [[ "$port" =~ ^[0-9]+$ ]] && [[ "$port" -ge 1 && "$port" -le 65535 ]]; then
    echo "Valid port: $port"
fi

# Verify file exists and is non-empty before parsing
if [[ -f "$logfile" && -s "$logfile" ]]; then
    echo "Ready to parse $logfile"
fi
```

---

## Safe Loops & Polling

```bash
# Safe line-by-line file reading (preserves spaces & backslashes)
while IFS= read -r line; do
    [[ -z "$line" || "$line" == \#* ]] && continue
    echo "Processing: $line"
done < targets.txt

# Poll until a host responds to ping
until ping -c 1 -W 1 "$target" > /dev/null 2>&1; do
    echo "Waiting for $target..."
    sleep 2
done
echo "$target is up."
```

---

## Redirection, `tee` & Text Parsing

```bash
# Silence both stdout and stderr (order matters: left-to-right)
ping -c 1 "$target" > /dev/null 2>&1

# View real-time output AND append to log file
nmap -sV "$target" | tee -a scan_results.txt

# Append to root-owned file safely
echo "10.10.10.5 target.htb" | sudo tee -a /etc/hosts > /dev/null

# Extended regex OR + whitespace-safe column extraction
whois "$target" | grep -E "NetRange|CIDR" | awk '{print $2}'
```

---

## Debugging & Linting

```bash
bash -n script.sh          # Syntax check only (does not execute)
bash -x script.sh          # Trace expanded commands (+ prefix)
bash -x -v script.sh       # Verbose raw lines + expanded trace
shellcheck script.sh       # Static analysis for quoting & logic bugs
```