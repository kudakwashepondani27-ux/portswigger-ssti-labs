# portswigger-ssti-labs
PortSwigger Web Security Academy — Server-Side Template Injection (SSTI) Labs

Maintained by: Kudakwashe Pondani
Focus: Template Engine Fingerprinting, Exploitation & Defensive Remediation
Hands-on write-ups documenting the detection, engine identification, exploitation, and remediation of Server-Side Template Injection (SSTI) vulnerabilities completed on PortSwigger Web Security Academy using Burp Suite.

📂 Solved SSTI Labs


Lab #	Lab Title	Template Engine	Technique & Defensive Fix
LAB-01
	Basic server-side template injection	Ruby (ERB)	<%= system(...) %> command execution; pass input as context data
LAB-02
	Basic server-side template injection (code context)	Python (Tornado)	Breaking out of expression context {{...}}; avoid user input in templates
LAB-03
	Server-side template injection using documentation	Java (FreeMarker)	freemarker.template.utility.Execute RCE; enable TemplateClassResolver sandbox


🛠️ Methodology & Tools

• Detection & Fingerprinting: Polyglot probe (${{<%[%'"}}%\.) followed by mathematical expressions ({{7*7}}, <%= 7*7 %>, ${7*7}).
• Tools Used: Burp Suite Proxy, Burp Repeater, and Browser Developer Tools.

📜 Related Certifications

CompTIA PenTest+ | CompTIA Security+ | Microsoft SC-200
