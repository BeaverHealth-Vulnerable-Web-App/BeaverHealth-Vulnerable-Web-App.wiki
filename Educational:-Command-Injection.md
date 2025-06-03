# Table of Contents
1.  [What is Command Injection?]
2.  [Why it Matters]
3.  [Risks of Command Injection]
4.  [Mitigation and Best Practices]
5.  [Command Injection Vulnerability in BeaverHealth]
6.  [ Command Injection Exploitation in BeaverHealth]
7.  [Injecting a Shell Command
Viewing Environment Variables
 Input Filtering After Patch
 Examples of Good and Bad Practice
Bad Practice
 Good Practice
Additional Resources

# What is Command Injection?

Command Injection is a critical web vulnerability that occurs when an application sends untrusted user input directly to the system shell. If this input is not sanitized, attackers can execute arbitrary commands on the server. This can lead to data leaks, privilege escalation, or even full system compromise.

Web applications often use system commands (e.g., grep, cat, ls) to process data. If user input is appended or interpolated into these commands without proper filtering, the input can be manipulated to alter command behavior.

Command injection attacks provide a direct path from a web interface to the operating system. This gives attackers the ability to:

Exfiltrate server-side data
Enumerate environment variables and filesystem structure
Launch additional exploits or malware
Chain into remote code execution depending on configuration
Command injection often bypasses application-level controls because it targets behavior at the system level.

If unpatched, command injection can result in:

Unauthorized data access (e.g., viewing secrets in env vars)
Service interruption via destructive commands (e.g., rm -rf)
Lateral movement within the server or internal network
Exposure of sensitive configurations, tokens, or keys
Examples of dangerous payloads: [CODE]

Mitigation and Best Practices

To mitigate command injection vulnerabilities:
Avoid shell execution: Use native language functions to process data (e.g., file filtering in code, not with grep)
Sanitize input: Remove or reject unsafe characters like ;, |, &&, backticks, etc.
Escape arguments: If shell execution is necessary, use safe escaping techniques or parameterized execution functions
Use whitelists: Only allow specific inputs or patterns
Log and monitor usage: Detect abuse of input fields meant for filtering or search


Command Injection Vulnerability in BeaverHealth

BeaverHealth's Request Medical Records page includes a filter box labeled "Filter Keywords." When secure, the input is sanitized before being passed to the backend command. However, when the Command Injection toggle is enabled:

The filter input is appended directly to a grep or similar command
The input is not escaped or validated
Arbitrary shell commands can be executed server-side

Command Injection Exploitation in BeaverHealth

Injecting a Shell Command
With the vulnerability enabled, a user can enter payloads like ; env into the filter box. The backend interprets this as a request to run the original search and execute the env command. [CODE]

Viewing Environment Variables

This command prints server environment variables directly to the page, confirming successful injection. These variables may include database URLs, secret keys, or file paths.

Input Filtering After Patch

When the vulnerability is disabled, the application blocks unsafe characters. Attempting the same payload will result in an error message or harmless search behavior with no shell execution.

Examples of Good and Bad Practice

Bad Practice

PHP: Unsanitized shell input

$cmd = "grep '$input' records.txt";
echo shell_exec($cmd);

Directly uses untrusted input without escaping.

Node.js (child_process)

const exec = require('child_process').exec;
exec(`grep '${req.query.term}' records.txt`, (err, stdout) => res.send(stdout));

Allows command chaining with shell metacharacters.

Python (os.system)

import os
os.system(f"grep '{user_input}' records.txt")

Vulnerable to input injection through string formatting.


Good Practice

PHP: Escape shell arguments

$term = escapeshellarg($input);
shell_exec("grep $term records.txt");

Node.js: Use spawn with argument array

const { spawn } = require('child_process');
const grep = spawn('grep', [req.query.term, 'records.txt']);
grep.stdout.on('data', data => res.send(data));

Python: Use subprocess with list args

import subprocess
subprocess.run(['grep', user_input, 'records.txt'])

This avoids shell interpretation entirely.

Additional Resources
