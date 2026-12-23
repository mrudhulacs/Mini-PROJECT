# FEDERATED DEEP LEARNING WITH ZERO TRUST SECURITY FOR PRIVACY-PRESERVING INTRUSION DETECTION IN SOFTWARE-DEFINED ENTERPRISE NETWORKS


## Project Overview

GenDFL-ZT is a privacy-preserving intrusion detection framework that combines Generative AI, Decentralized Federated Learning (DFL), and Zero Trust Security.

The project aims to detect malicious network traffic while reducing the need to share sensitive network data between participating peers.

It uses the CICIDS2017 dataset to evaluate intrusion detection performance under clean and poisoned network conditions.

## Objectives

- Develop a privacy-preserving intrusion detection system.
- Apply decentralized federated learning across multiple peers.
- Use a Conditional Variational Autoencoder (CVAE) to generate synthetic network traffic.
- Apply Zero Trust verification to identify and reject malicious peers.
- Compare the proposed approach with centralized learning, FedAvg, and plain DFL.
- Evaluate model performance under clean and poisoned conditions.

## Technologies Used

- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- CICIDS2017 Dataset
- Generative AI – CVAE
- Decentralized Federated Learning
- Zero Trust Security

## Dataset

**Dataset:** CICIDS2017

The CICIDS2017 dataset contains benign and malicious network traffic used for evaluating intrusion detection systems.

The experiment uses preprocessed training and testing data with 30 features.

| Dataset | Benign Samples | Attack Samples |
|---|---:|---:|
| Training | 1,676,045 | 340,593 |
| Testing | 419,012 | 85,148 |

## Proposed Methodology

The proposed GenDFL-ZT framework consists of the following stages:

1. **Data Preprocessing:** Load and prepare the CICIDS2017 network traffic dataset.
2. **Peer Creation:** Simulate six participating peers with distributed data.
3. **Synthetic Data Generation:** Use a Conditional Variational Autoencoder (CVAE) to generate synthetic network traffic.
4. **Local Model Training:** Train a 1D-CNN intrusion detection model at the participating peers.
5. **Decentralized Learning:** Exchange model information through a peer-to-peer network without depending on a central aggregation server.
6. **Zero Trust Verification:** Verify peer behaviour and reject suspicious or malicious peer connections.
7. **Performance Evaluation:** Compare the proposed method with centralized learning, FedAvg, and plain DFL.

## System Configuration

| Parameter | Configuration |
|---|---|
| Dataset | CICIDS2017 |
| Number of Peers | 6 |
| Model | 1D-CNN |
| Model Parameters | 8,609 |
| Communication Rounds | 10 |
| Synthetic Data Generator | CVAE |
| Malicious Peer | Peer 5 |
| Network Topology | Ring with random chords |

## Experimental Results

The following results were obtained from the project notebook.

### 1. Accuracy Comparison

| Approach | Clean Accuracy | Poisoned Accuracy |
|---|---:|---:|
| Centralized | 96.48% | 96.68% |
| FedAvg | 95.61% | 91.03% |
| Plain DFL | 94.79% | 83.11% |
| **GenDFL-ZT** | **94.39%** | **95.48%** |

### 2. Precision Comparison

| Approach | Clean Precision | Poisoned Precision |
|---|---:|---:|
| Centralized | 82.92% | 84.65% |
| FedAvg | 88.19% | 98.97% |
| Plain DFL | 78.27% | 0.00% |
| **GenDFL-ZT** | **77.60%** | **90.55%** |

### 3. Recall Comparison

| Approach | Clean Recall | Poisoned Recall |
|---|---:|---:|
| Centralized | 99.67% | 98.13% |
| FedAvg | 85.46% | 47.36% |
| Plain DFL | 95.70% | 0.00% |
| **GenDFL-ZT** | **93.91%** | **81.77%** |

### 4. F1-Score Comparison

| Approach | Clean F1-Score | Poisoned F1-Score |
|---|---:|---:|
| Centralized | 90.53% | 90.89% |
| FedAvg | 86.80% | 64.07% |
| Plain DFL | 86.11% | 0.00% |
| **GenDFL-ZT** | **84.98%** | **85.94%** |

### 5. Zero Trust Verification Results

| Evaluation | Result |
|---|---:|
| Malicious peer links rejected | 30 |
| Honest links wrongly rejected | 0 |
| Attack caught – Clean network | 96.72% |
| Attack caught – Poisoned network | 88.95% |
| Benign false quarantine – Clean network | 2.32% |
| Benign false quarantine – Poisoned network | 0.51% |

### 6. Synthetic Data Evaluation

| Metric | Result |
|---|---:|
| Benign feature mean absolute difference | 0.0012 |
| Attack feature mean absolute difference | 0.0050 |
| TSTR Accuracy | 43.57% |
| TSTR Recall | 89.50% |
| TSTR F1-Score | 34.88% |

TSTR refers to Train on Synthetic, Test on Real data.

### 7. Membership Inference AUC

| Approach | Clean AUC | Poisoned AUC |
|---|---:|---:|
| Centralized | 0.5000 | 0.5189 |
| FedAvg | 0.4958 | 0.5246 |
| Plain DFL | 0.4888 | 0.5000 |
| **GenDFL-ZT** | **0.4868** | **0.4906** |

## Key Findings

- GenDFL-ZT achieved 95.48% accuracy under the poisoned evaluation.
- The proposed approach achieved an F1-score of 85.94% under poisoned conditions.
- The Zero Trust verification experiment rejected 30 malicious peer links.
- No honest peer links were wrongly rejected in the reported verification experiment.
- The membership inference AUC for GenDFL-ZT was 0.4868 under clean conditions and 0.4906 under poisoned conditions.
- The results demonstrate the potential of combining decentralized learning, synthetic data generation, and Zero Trust verification.

*Note: These values are the experimental outputs recorded in the project notebook. They represent this particular simulation and should not be interpreted as a guarantee of performance in real-world networks.*

## Project Structure

```text
MINIPROJECT/
│
├── GenDFL_ZT_CICIDS2017_Checkpointed_Colab_(1).ipynb
│
└── README.md
```

## How to Run the Project

1. Open the notebook in Google Colab.
2. Mount Google Drive if required.
3. Place the CICIDS2017 dataset in the expected Google Drive folder.
4. Run the notebook cells in sequence.
5. Execute the preprocessing and model-training stages.
6. Run the decentralized learning and Zero Trust verification experiments.
7. Review the generated performance metrics and plots.

## Conclusion

GenDFL-ZT combines Generative AI, Decentralized Federated Learning, and Zero Trust Security to develop a privacy-preserving intrusion detection framework.

The experimental results show that the proposed approach maintains better performance than plain DFL under the poisoned evaluation, while its Zero Trust verification mechanism identifies and rejects malicious peer links.

This project demonstrates a promising approach to improving security and privacy in distributed network intrusion detection.

## Future Enhancements

- Deploy the framework in a real distributed network environment.
- Evaluate the model using additional intrusion detection datasets.
- Improve the synthetic traffic generation process.
- Explore more advanced Zero Trust verification mechanisms.
- Test the framework against additional types of adversarial attacks.
- Improve scalability by increasing the number of participating peers.

## Team Members

- **Mrudhula CS**
- **Dhanashree A**
- **Sirisha P**

## Institution

Saveetha Engineering College  
Department of Computer Science and Engineering

## References

- CICIDS2017 Dataset – Canadian Institute for Cybersecurity.
- Research literature on Federated Learning and Decentralized Federated Learning.
- Research literature on Zero Trust Security.
- Research literature on Generative AI and Conditional Variational Autoencoders.