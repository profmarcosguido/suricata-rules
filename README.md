# Suricata Custom Rules

Conjunto de regras personalizadas para utilização com:

- OPNsense
- Suricata 7
- Wazuh

Objetivos:

- Detectar Port Scan
- Detectar DDoS
- Detectar Malware
- Detectar Botnet
- Detectar Recon
- Detectar Ataques IPv6
- Detectar Ataques Web

As regras seguem SID próprios iniciando em 9000000.
	
	
9000000-9000099    Recon

9000100-9000199    Portscan

9000200-9000299    DDoS

9000300-9000399    SSH

9000400-9000499    RDP

9000500-9000599    SMB

9000600-9000699    FTP

9000700-9000799    Malware

9000800-9000899    Botnet

9000900-9000999    DNS

9001000-9001099    HTTP

9001100-9001199    SQLi

9001200-9001299    XSS

9001300-9001399    LFI

9001400-9001499    RFI

9001500-9001599    IPv6

9001600-9001699    SMTP

9001700-9001799    Exploit

9001800-9001899    Misc