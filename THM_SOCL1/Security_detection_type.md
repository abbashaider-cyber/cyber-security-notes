## Security Operations Center (SOC) - Key Concepts

### 1. **True Positive (TP)**

- **Definition:**  
  A situation where the SOC correctly identifies and detects an actual security threat or attack.
- **Explanation:**  
  When an attack occurs, and the SOC's detection system accurately raises an alert, it is considered a true positive.
- **Importance:**  
  Critical for timely response and mitigation of real threats.
- **Example:**  
  Detection of malware infiltration or unauthorized access accurately triggering an alert.
- **Hinglish Line:**  
  **"Jab SOC sahi se attack ko pakad leta hai, usko hum kehte hain True Positive."**

---

### 2. **False Positive (FP)**

- **Definition:**  
  A situation where the SOC incorrectly identifies benign or normal activity as a security threat.
- **Explanation:**  
  The detection system raises an alert for activities that are actually harmless or legitimate.
- **Impact:**  
  Can lead to alert fatigue, wasted resources, and unnecessary investigations.
- **Example:**  
  A scheduled backup process is mistakenly flagged as malicious activity and generates an alert.
- **Hinglish Line:**  
  **"Jab SOC galat se normal activity ko threat samajh leta hai, usko False Positive kehte hain."**

---

### 3. **True Negative (TN)**

- **Definition:**  
  When there is no actual threat, and the SOC correctly recognizes that the system is safe, resulting in no alert.
- **Explanation:**  
  The system correctly interprets normal activity as non-malicious.
- **Significance:**  
  Ensures that legitimate activities are not disrupted and reduces false alarms.
- **Example:**  
  Normal user login activity that does not trigger any alerts.
- **Hinglish Line:**  
  **"Jab SOC sahi se samajh jaata hai ke koi threat nahi hai, toh usko True Negative kehte hain."**

---

### 4. **False Negative (FN)**

- **Definition:**  
  When an actual threat or attack occurs, but the SOC fails to detect it, resulting in no alert.
- **Explanation:**  
  The system misses the threat, which can lead to damage or data breach.
- **Risks:**  
  Can cause significant security incidents if threats go unnoticed.
- **Example:**  
  Sophisticated malware attack that bypasses detection mechanisms and remains unnoticed.
- **Hinglish Line:**  
  **"Jab SOC attack ko miss kar deta hai, usko False Negative kehte hain."**

---

## Summary Table

| **Term**                | **Definition**                                | **Scenario**                   | **Impact**                             |
| ----------------------- | --------------------------------------------- | ------------------------------ | -------------------------------------- |
| **True Positive (TP)**  | Correct detection of an actual threat         | Attack occurs, alert generated | Enables quick response                 |
| **False Positive (FP)** | Incorrect detection of a non-threat as threat | No attack, but alert triggered | Wastes resources, causes alarm fatigue |
| **True Negative (TN)**  | Correctly identifies no threat                | No attack, no alert            | Maintains normal operations            |
| **False Negative (FN)** | Missed detection of an actual threat          | Attack occurs, no alert        | Can lead to security breach or damage  |

**Easy Way**

True Positive: Sahi pakad liya ki koi problem hai.
False Positive: Galat pakad liya ki problem hai, lekin nahi.
True Negative: Sahi pehchana ki koi problem nahi.
False Negative: Galat samjha ki koi problem nahi, lekin hai.
