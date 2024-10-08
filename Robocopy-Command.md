robocopy <source> <Destination>

Common:
*  /ZB - use restartable mode
*  /S - Copies Subdirectories, but not empty ones
*  /E - Copies Subdirectories, including empty ones
*  /J - copy using unbuffered I/O (recommended for large files)
*  /R:n - number of Retries on failed copies: default 1 million
*  /W:n - Wait time between retries: default is 30 seconds

Logging:
*  /LOG:file - output status to LOG file (overwrite existing log)
*  /LOG+:file - output status to LOG file (append to existing log)

Modified files:
*  /XC - eXclude Changed files
*  /XN - eXclude Newer files
*  /XO - eXclude Older files
*  /XX - eXclude eXtra files and directories
*  /XL - eXclude Lonely files and directories
*  /IS - Include Same files
*  /IT - Include Tweaked files

Other:
*  /EFSRAW - copy all encrypted files in EFS RAW mode