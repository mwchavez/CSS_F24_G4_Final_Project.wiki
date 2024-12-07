### Wireshark
- Tool for capturing and analyzing network packets.
- Used for detecting anomalies such as malformed packets or DDoS indicators.

### Suricata
- Open-source IDS/IPS and network monitoring tool.
- Installed via `sudo apt install suricata`.
- Configured to analyze network traffic and detect potential threats.

### DeepMAL
- A deep learning model designed for malware traffic detection.
- Operates on raw data, eliminating the need for handcrafted features.
- Uses 1D-CNN and LSTM layers to capture spatial and temporal patterns in packet flows.

### Linux Subsystem Setup
- Installed using the command: `wsl --install`.

---

# Deep Learning Model

### Purpose
Develop a model to automate packet filtering, reducing the need for human intervention.

### Data Source
- **malware-traffic-analysis.net** (used educationally without downloading restricted files).
- **Stratosphere IPS Dataset**: Publicly available dataset for testing DeepMAL.

### Approach
1. Extract traffic features from PCAP files.
2. Train the model on normal and malicious traffic patterns.
3. Evaluate using metrics such as accuracy, recall, and ROC AUC.

### Key Features of DeepMAL
- **Raw Packet Input**: Processes data without requiring preprocessing.
- **Architectural Layers**: Combination of convolutional (1D-CNN) and recurrent (LSTM) layers for robust feature extraction.
- **Performance**: Outperforms shallow models in malware detection and classification.