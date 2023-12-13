💀👼In this team activity we are going to wear two hats.  The attacker will create proof of concept ransomware and the defender will seek to mitigate the threat.  This is the dichotomy of cyber security that we must deal with.

## Attacker
As the attacker, we wanted to create a basic Python script that will use an encryption key to encrypt an entire file directory. As we are using this on our own devices, we wanted to put some safeguards in place. These safeguards included:

* Targetting a SPECIFIC file directory on the Desktop, not the entire computer file directory.
* Allowing the encryption to target .txt, .pdf, .docx, etc.
* Blacklisting the encryption of .sys, .ini, .exe, etc. (The more important files you don't want encrypted in case the specific file directory doesn't work.)

We then wanted to make a "Decrypter" to decrypt the files we encrypted. This was simple to do as we reused the same key we used to encrypt the files in the first place.

## Defender