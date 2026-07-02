# LOGS_ANALYZER
An automated analysis tool developed in Python, designed for detecting and filtering events within system log files. This script is a fundamental asset for automation in Cybersecurity and Digital Forensics tasks.

def log_analyzer(file_path,user_input):
    """
    Analyzing file looking for concidence.
    """
    print(f"[*] STARTING SEARCH IN: {file_path}...")
    found = False
    try:
        with open(file_path,'r') as file:
           
           for line in file:
               
               if user_input.lower() in line. lower():
                print(f"[!] ALERT FOUND IN LOG: {line.strip()}")
                found = True
           if not found:
              print("concidences not found.")

    except FileNotFoundError:
        print(f"Error: file '{file_path}' not found.")
    except Exception as e:
        print(f"UNEXPECTED ERROR : {e}")
        
