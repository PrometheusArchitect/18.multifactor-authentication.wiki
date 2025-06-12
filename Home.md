
## Multi-Factor Authentication (MFA)

MFA is a security measure that requires users to provide two or more distinct verification factors to gain access to an account or system. This goes beyond traditional Single-Factor Authentication (SFA), which typically relies solely on a password.

**Purpose of MFA:**

* **Enhanced Security:** MFA significantly boosts security by making it harder for unauthorized individuals to access accounts, even if they manage to steal a password.
* **Prevention of Account Takeovers:** It prevents attackers from easily gaining access to your account by stealing credentials like passwords.
* **Protection of Sensitive Information:** By requiring multiple factors, MFA makes it much more difficult for hackers to obtain sensitive data, such as biometric information or authentication device details.

### Authentication Categories (Factors)

Authentication methods are generally categorized into three distinct types:

1.  **Something You Know (Knowledge Factor):**
    * This includes information that only the legitimate user should possess.
    * **Examples:** Passwords, PINs, security questions.

2.  **Something You Have (Possession Factor):**
    * This refers to a physical item or device that belongs to the user.
    * **Examples:**
        * Physical security keys (e.g., YubiKey, **FIDO2 security keys**)
        * Smartphones (for push notifications, authenticator apps, SMS codes)
        * **OATH hardware/software tokens**
    * **Security Note:** Physical possession factors are harder to duplicate or steal remotely by a hacker.

3.  **Something You Are (Inherence Factor - Biometrics):**
    * This category leverages unique biological characteristics of the user.
    * **Examples:** Fingerprint scans, iris scans, facial recognition, voice recognition.

### The Fundamental Combination for MFA

True MFA requires a combination of **at least two** different categories of authentication factors. For example, a common MFA setup combines:

* **Something you know** (password)
* **AND**
* **Something you have** (phone for an authenticator app or SMS code)
* **OR**
* **Something you are** (biometric scan)

This multi-layered approach ensures that even if one factor is compromised (e.g., a stolen password), the hacker still needs to bypass another distinct factor (e.g., your physical phone or your biometric data).

### Common MFA Implementations and Considerations with Microsoft Entra ID

**Microsoft Entra ID** automates MFA prompts during sign-in, allowing users to choose from various registered verification methods. Administrators can enforce specific methods, or users can manage them in their MyAccount.

* **Microsoft Authenticator App:** A widely used method, providing one-time passcode (OTP) time-sensitive codes or push notifications.
* **Windows Hello for Business:** Utilizes biometrics (fingerprint or face) for secure login.
* **Physical Security Keys:** (e.g., FIDO2 security keys) Considered a strong option for "something you have" due to their resistance to remote attacks.
* **OATH hardware/software tokens:** Another robust "something you have" option.
* **SMS and Voice Calls:** While common, SMS and voice call-based MFA are generally seen as **less secure** than authenticator apps or physical keys due to potential vulnerabilities like SIM swapping.

### Microsoft Security Defaults

* Microsoft offers "security defaults" which are recommended settings that are automatically applied to enhance security.
* These defaults are designed to provide a **baseline level of identity security** and are particularly suitable for organizations seeking basic protection, especially those using the **free tier of Microsoft Entra ID licensing**.
* They include enforcing MFA registration for all users, requiring MFA for administrators, and prompting all users for MFA when needed.
* **Consideration:** While beneficial for foundational security, Microsoft's default settings might not be sufficient for organizations with highly complex structures or those requiring highly detailed and customized security configurations.

![NotebookLM Mind Map](https://github.com/user-attachments/assets/793c39a5-435e-4820-a58b-4d112a29bf8d)
