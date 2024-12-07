### Methodology
1. **Packet Analysis**:
   - Analyze old PCAP files using Wireshark.
   - Identify indicators of malicious activity (e.g., high packet volume, unusual source IPs).
2. **Suricata Configuration**:
   - Configure rules for real-time traffic analysis.
3. **Deep Learning Model**:
   - Implement model training for packet filtering automation.
   - Use normalized raw byte streams as input for DeepMAL.

### Screenshots/Diagrams
1. **Test with Wireshark:
![Screenshot 2024-12-06 195101](https://github.com/user-attachments/assets/7fb3336e-5d18-49c7-b3a8-04e609bb3dc3)
   - Wireshark is a powerful tool for traffic capturing and analysis, however, it does not offer any type of IDS (Intrusion Detection System). This means it is useful for inspecting what has already happened on a network, but it cannot proactively detect or block attacks as they occur. 
2. **Suricata: To begin working with Suricata we first moved the command prompt to a Linux Subsystem, for this I began looking on the windows website. And from there I was giving the command “wsl --install.” 
From there we downloaded Suricata, for this we did use the help of ChatGPT at first, we wanted to utilize a container, but this seemed like with the time constraints of also having to learn how Suricata works, we opted for the options that were provided and did further research into how and why they worked. 
![Screenshot 2024-12-06 195417](https://github.com/user-attachments/assets/156313c3-e408-4bbc-bf13-1629a00e1fa7)

