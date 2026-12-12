# my-1st-repo

**About me**
```
python
colors = [Fore.RED, Fore.YELLOW, Fore.GREEN, Fore.BLUE, Fore.MAGENTA]
text = "Hello, I'm Matty and I've worked for Lincolnshire Police for over 5 years in various roles within the Digital and Data Directorate. My most recent roles being System Configuration Specialist and currently as a Solutions Analyst.
 
I decided to undertake the DTSP apprenticeship for two main reasons. Firstly, I hold a DipHE in Software Engineering and wanted to build on my existing knowledge and gain a higher-level qualification. Secondly, my long-term ambition is to move into a Solutions Architect role, and I'm hoping the knowledge, skills and experience gained throughout this course will help me achieve this."
for _ in range(3):  # Repeat animation 3 times
    for c in colors:
        print(c + text, end="\r")  # Overwrite same line
        time.sleep(0.5)

print(Style.RESET_ALL)  # Reset styles
```
