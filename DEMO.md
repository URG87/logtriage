# Demo

A short walkthrough of the tool running end to end.

## Record a short demo (2 to 3 minutes)
Show these steps on screen (a screen recording, or a few clear screenshots):

1. Install and configure:
   ```
   pip install -r requirements.txt
   export QWEN_BASE_URL="http://your-server:8000/v1"
   export QWEN_API_KEY="your-api-key"
   ```
2. Show the help so viewers see the options:
   ```
   python logtriage.py --help
   ```
3. Run it on a real log and generate a rule:
   ```
   python logtriage.py --input ssh_auth_log.txt --output results.csv --rule sigma --rule-out rule.txt
   ```
4. Open `results.csv` and `rule.txt` to show the output.
5. Run the tests to show they pass:
   ```
   python -m pytest
   ```
6. Run the Semgrep static analysis scan:
   ```
   semgrep scan --config auto logtriage.py
   ```

## Example run

My saved results from testing LogTriage:

- Total log entries: 20
- BENIGN: 14
- SUSPICIOUS: 6
- MALICIOUS: 0
- Unit tests: 5 passed
- Semgrep scan: 0 findings

## Demo Screenshots
![Project demonstration](Screen%20Shot%202026-11-28%20at%2010.41.46%20AM.png)
### Semgrep Security Scan

![Semgrep results](semgrep-results.png)

### Unit Testing Results

![Unit tests](unit-tests.png)

### Command Line Interface

![CLI help and passing tests](cli-help.png)

### CSV Results and Generated Sigma Rule

![CSV and Sigma results](csv-and-sigma-results.png)

### JSON Output Results

![JSON classification results](json-results.png)

### Successful End-to-End Run

![Full run results](full-run-results.png)

The tool successfully analyzed 20 log entries and generated CSV, JSON, and Sigma rule output file's.

## Conclusion

My tool analyzes security logs and identifies normal, suspicious, and malicious activity. In the future, I would like to improve its accuracy and test it with more security log files.
