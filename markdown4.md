# Checking PDF file for Malware

There are many different tools out there that can help you find malware on a system or file. At times, Many phishing attacks have loads of malware with in files that they may attach to an email. Here is one way I use Kali to look and see if malware is with in a certain pdf file. I will also show you a way that you can convert a file to a pdf file so you can use the tool to search for malware.
# 
You first want to grab the file you are wanting to check for malware. If the file is a `.txt` file, then you will be able to use this, but you will have to convert it to a pdf file.

* First, update and install enscript ghostscript. GNU Enscript and Ghostscript work together as a command-line pipeline to convert plain text files into formatted PDFs.
  * `sudo apt update && sudo apt install enscript ghostscript`

* After this is completed, insert the name of your file that ends in `.txt`, and then use the same file name and insert it as `.pdf`. From there you file will then be converted to a PDF. 
  * `enscript <filename.txt> -o - | ps2pdf - <filename.pdf>`
    
* Once this is done, you can then use `pdfid` to search the file for malware.
  * `pdfid <filename.pdf>`
  
* After you run this, you will then be shown information about that file.
  * <img width="650" height="350" alt="Screenshot 2027-01-01 032356" src="https://github.com/user-attachments/assets/8f4dc672-dd0d-4e0d-9cd9-548286c6ce7d" />

*  Two areas you need to look at, `/OpenAction` & `/JavaScript`. If there is a "1" next to `/OpenAction`, this indicates that there is something that automatically runs once the file has opened. If there is a "1" next to `/JavaScript`, this means that there is a script within the file. Both can be seen as a suspicion for the file containing malware.  
 

