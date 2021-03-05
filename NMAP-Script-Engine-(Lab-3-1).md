Make sure everything is in host-only networking

Nmap --script auth IP_Address
Nmap --script vuln IP_Address
Nmap --script brute IP_Address
Nmap --script exploit IP_Address
Nmap --script fuzzer IP_Address


Vuln - This shows me the common vulnerabilities that target one is susceptible to. For example, nmap shows that target one is using Diffie Hellman exchange therefore it is vulnerable to man-in-the-middle attacks. It also tells me that this box is vulnerable to DoS attacks

Brute -  This command attempted to guess the credentials of the user to gain access to the system. If it tried longer it probably would have gained access eventually.

Exploit -  This command failed for the most part didn’t reveal any new information. All of the scripts failed execution.

Fuzzer - The command was unable to “fuzz” the target. It just showed me the closed and open ports on the box.
