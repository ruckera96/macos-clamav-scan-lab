# macOS Malware Scanning Lab with Homebrew and ClamAV

A personal IT support lab documenting how I installed Homebrew and ClamAV, updated ClamAV's detection definitions, and scanned macOS files and folders from Terminal.

## Project goal

Practice command-line software installation, antivirus definition updates, targeted file scanning, and reading scan results while investigating unexpected computer shutdowns.

## Environment and tools

- macOS
- Terminal and Zsh
- Homebrew
- ClamAV (`clamscan` and `freshclam`)

## What I did

1. Installed Homebrew using the installer from [brew.sh](https://brew.sh/).
2. Verified that Terminal could run Homebrew:

   ```sh
   brew --version
   ```

3. Installed ClamAV:

   ```sh
   brew install clamav
   ```

4. Set up the sample FreshClam configuration and updated the detection definitions. This setup step is normally needed once:

   ```sh
   cp "$(brew --prefix)/etc/clamav/freshclam.conf.sample" "$(brew --prefix)/etc/clamav/freshclam.conf"
   sed -i '' 's/^Example/#Example/' "$(brew --prefix)/etc/clamav/freshclam.conf"
   freshclam
   ```

5. Scanned Downloads and a selected folder recursively, reporting only detections:

   ```sh
   clamscan -r --infected "$HOME/Downloads"
   clamscan -r --infected "/path/to/your/folder"
   ```

   Replace the example folder path with a folder you are authorized to scan. You can also type the command up to the final space, drag a file or folder from Finder into Terminal, then press Return.

6. Reviewed the scan summary and followed up on the computer's shutdown symptoms separately.

## Results

The scans I ran reported **zero infected files**. That means ClamAV found no matches for known signatures in the scanned items at that time. It does not prove that every file is safe or explain the shutdowns by itself.

## Skills practiced

- Installing command-line tools with Homebrew
- Updating antivirus definitions
- Running full and targeted folder scans
- Reading command output and scan summaries
- Separating scan evidence from conclusions during troubleshooting

## Safety and limitations

- ClamAV scans for known signatures; it cannot guarantee that a system is malware-free.
- A scan does not automatically delete flagged files. Review a detection before taking action; do not open a flagged file.
- Start with folders you own, such as Downloads. Permission errors can cause files to be skipped.
- Do not post personal file paths, usernames, private scan logs, or screenshots containing personal information.
- This project documents a personal lab, not professional incident response or malware removal.

## Evidence to add

To make the project easier to review, add a screenshot of the sanitized scan summary or a short text sample showing the command and final summary. Remove usernames and personal paths first. Do not invent or edit scan results.
