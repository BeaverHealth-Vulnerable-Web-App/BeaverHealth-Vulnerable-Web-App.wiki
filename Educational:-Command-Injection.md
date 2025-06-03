# Table of Contents

1.  [What is Command Injection?](#what-is-command-injection)
2.  [Why it Matters](#why-it-matters)
3.  [Risks of Command Injection](#risks-of-command-injection)
4.  [Mitigation and Best Practices](#mitigation-and-best-practices)
5.  [Command Injection Vulnerability in BeaverHealth](#command-injection-vulnerability-in-beaverhealth)
6.  [Command Injection Exploitation in BeaverHealth](#command-injection-exploitation-in-beaverhealth)
    1.  [Injecting a Shell Command](#injecting-a-shell-command)
    2.  [Viewing Environment Variables](#viewing-environment-variables)
    3.  [Input Filtering After Patch](#input-filtering-after-patch)
7.  [Examples of Good and Bad Practice](#examples-of-good-and-bad-practice)
    1.  [Bad Practice](#bad-practice)
    2.  [Good Practice](#good-practice)
8.  [Additional Resources](#additional-resources)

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

1. Unauthorized data access (e.g., viewing secrets in env vars)
2. Service interruption via destructive commands (e.g., rm -rf)
3. Lateral movement within the server or internal network
4. Exposure of sensitive configurations, tokens, or keys

# Mitigation and Best Practices

To mitigate command injection vulnerabilities:
- Avoid shell execution: Use native language functions to process data (e.g., file filtering in code, not with grep)
- Sanitize input: Remove or reject unsafe characters like ;, |, &&, backticks, etc.
- Escape arguments: If shell execution is necessary, use safe escaping techniques or parameterized execution functions
- Use whitelists: Only allow specific inputs or patterns
- Log and monitor usage: Detect abuse of input fields meant for filtering or search


# Command Injection Vulnerability in BeaverHealth

BeaverHealth’s **Request Medical Records** page includes a **Filter Keywords** input.  
When the **Command Injection toggle** is **off**, user input is sanitized before it’s passed to the backend.  
When the toggle is **on**, the input is concatenated directly into a `grep` (or similar) shell command:

* **Unescaped / unvalidated input** ➜ shell metacharacters are allowed  
* **Result** ➜ attackers can append arbitrary commands and execute them server-side


# Command Injection Exploitation in BeaverHealth

## Injecting a Shell Command

1. Enable the Command Injection toggle.

2. In the Filter Keywords box, submit ; env.

3. The backend runs the original grep plus env, leaking environment variables to the page.

4. Viewing Environment Variables

Viewing Environment Variables <a id="viewing-environment-variables"></a>

Successful injection dumps variables such as database URLs, secret keys, and path info directly to the UI—clear proof of RCE potential.
Input Filtering After Patch <a id="input-filtering-after-patch"></a>

With the toggle disabled, the same payload is rejected. Unsafe characters trigger an error and nothing is executed.

Input Filtering After Patch

When the vulnerability is disabled, the application blocks unsafe characters. Attempting the same payload will result in an error message or harmless search behavior with no shell execution.

# Examples of Good and Bad Practice

# Bad Practice

PHP: Unsanitized shell input

`$cmd = "grep '$input' records.txt";`
`echo shell_exec($cmd);`

Directly uses untrusted input without escaping.

Node.js (child_process)

`const exec = require('child_process').exec;`
`exec(`grep '${req.query.term}' records.txt`, (err, stdout) => res.send(stdout));`

Allows command chaining with shell metacharacters.

Python (os.system)

`import os
os.system(f"grep '{user_input}' records.txt")`

Vulnerable to input injection through string formatting.


# Good Practice

PHP: Escape shell arguments
`
$term = escapeshellarg($input);
shell_exec("grep $term records.txt");
`
Node.js: Use spawn with argument array

`const { spawn } = require('child_process');
const grep = spawn('grep', [req.query.term, 'records.txt']);
grep.stdout.on('data', data => res.send(data));`

Python: Use subprocess with list args

`import subprocess
subprocess.run(['grep', user_input, 'records.txt'])`

This avoids shell interpretation entirely.

# Additional Resources

Additional Resources

- OWASP Top 10 – A03: Injection

- CWE-77 – Command Injection
