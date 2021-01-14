# HAT - Hashcat Automation Tool

HAT was built out of the need to quickly automate multiple different attacks with a higher likelihood of success based on known information about the hash or by testing what users are more likely to do, especially in the case of AD NTLM hashes.

Firstly make sure you update the wordlist directory to where you wordlists are and create the following directory's within.

The directory structure that HAT expects is.. (of course you can just amend the code to your own needs)

-> /opt/worliststs/rockyou.txt  
-> /opt/wordlists/1GB-4GB/  
-> /opt/wordlists/4GB+/  
-> /opt/wordlists/english-words/  
-> /opt/wordlists/merged_list/  

The first menu options allows you to select either a single hash, - A hash you can simply paste or type in, Upload a Hash from a file, Input a Hash and filter out just usernames (not machine accounts), Input a Wireless Capture file, Run stats on hashes, display loot found in full, display loot key information and finally a list of the hashes that are uploaded from a given file.

# Menus  
(0) Input OS - Singular Hash - (MD5, NTLM, NetNTLMv1/2, Kerberos)  
(1) Input OS - Hashes From File - (MD5, NTLM, NetNTLMv1/2, Kerberos)  
(2) Input Hash Dump & filter out usernames - e.g. useful for NTDS.dit  
(3) Input Wireless - Capture From File - (WPA-EAPOL-PBKDF2) {*.cap, *.hccapx}  
(4) Run Statistical Analysis on l00t  
(5) Display l00t - Full Dump  
(6) Display l00t - Key Information Summary (BETA)  
(7) Display Hashes Uploaded - Full Dump  






