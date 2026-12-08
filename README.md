This Project is a simple Intrusion Detection System designed to search for Packets within your system and determine if there are any suspicious packets infiltrating your system, whether they seem out of pattern or if an unauthorized IP address is attempting to scan your system. WARNING: This code only works on Windows.

PREREQUISITES:
- Latest version of Python (Install from the Microsoft Store or VSCode will not detect it in the terminal)
- Scapy
- Npcap
- nmap

INSTRUCTIONS:
1. Go to the Intrusion Detection Code page in this repository and copy the entire code.
2. Run Visual Studio Code as Administrator since capturing raw network packets requires more privileges.
3. Go to File in the top-right corner of the page and create a new folder. Then create a new file within the folded titled IDS.py
4. Ensure that Scapy is installed; if not, open the terminal by using the shortcut (CTRL + ~) and run the command: (pip install scapy). Make sure that Npcap is installed as well; it must be installed manually from the website. Similar idea to nmap.
5. Set up a virtual environment by typing the keyboard shortcut (CTRL+SHIFT+P) then run the command | Python: Create Environment | then select the Venv environment followed by the Python version you installed.
6. Paste the entire line of code from the repository and hit (CTRL + S) to save the file.
7. Open the terminal (CTRL + ~) and ensure that (.venv) is showing before your directory path.
8. Type python ids.py (The name of the file), press Enter, and then the terminal should be running and scanning packets until you decide to stop it by hitting (CTRL + C).
9. Run a second terminal to simulate a test attack by typing (nmap -sT -p 1-50 127.0.0.1) so that it scans the machine, triggering Scapy.
    And that's all there is to it!

   Note: the project doesn't have a way to log the alerts or packets scanned; it just detects them.
