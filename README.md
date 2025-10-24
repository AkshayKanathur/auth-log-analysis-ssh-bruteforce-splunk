# Investigating SSH brute-force using Splunk and sample auth log
This project simulates analysing auth log usimg splunk to find things like user with the most SSH brute-force attempts, tracing ip of a specific user, how many times a user failed to login.

## Tools Used
- Splunk enterprise
- Kali linux

## Steps Performed
- Imported auth log file to splunk
- Analysed fields
- Used SPL (Search Processing Language) to perform tasks like
  - Which user has attempted most number of SSH brute attack attempt?
    - SPL query used:
    ```bash
    source="linux_auth_logs.json" host="kali" sourcetype="_json" event="Failed password" 
    | stats count by user 
    | sort -count
    ```
  - What is the IP Address of the user “thor”?
    - SPL query used:
    ```bash
    source="linux_auth_logs.json" host="kali" sourcetype="_json" user="thor"
    ```
  - How many times user “thor” failed to login?
    - SPL query used:
    ```bash
    source="linux_auth_logs.json" host="kali" sourcetype="_json" event="Failed password" user="thor" 
    | stats count by "event"
    ```

## Screenshots
<img width="1920" height="1020" alt="1" src="https://github.com/user-attachments/assets/c1656ac9-c2b5-428c-a8f1-fe8fbbb243b6" />
<img width="1920" height="1020" alt="2" src="https://github.com/user-attachments/assets/c2761372-129e-4ec2-b834-a6433b4413c0" />
<img width="1920" height="1020" alt="3" src="https://github.com/user-attachments/assets/ee13fcb8-b5b3-4687-a967-13f1b242e1ff" />

## Outcome
Successfully analysed auth log file using SPL to find informations related to brute-force attempt.

## Note
This was a self-simulated lab exercise for
