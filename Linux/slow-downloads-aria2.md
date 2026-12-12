# How I Fixed Slow Cisco Networking Academy Downloads on Ubuntu Using aria2

## The Problem

While setting up my cybersecurity lab environment, I needed to download the Cisco Cybersecurity Lab VM Workstation (`.ova`) from Cisco Networking Academy.

Despite having an internet download speed of approximately 4 MB/s, Google Chrome was downloading the file at just **10 KB/s**.

I initially suspected a network problem, so I started troubleshooting.

## 1. Testing Network Connectivity

I used the `ping` command to test connectivity to Cisco:

```bash
ping -c 5 cisco.com
```

The results showed:

- 0% packet loss.
- Average latency of approximately 399 ms.
- Response times ranging from 343 ms to 574 ms.

My general internet speed was approximately 4 MB/s, suggesting that the problem was specific to the download rather than my overall internet connection.

## 2. Identifying the Download Host

I inspected the download URL and discovered that the file was hosted on an Amazon Web Services (AWS) S3 endpoint:

```text
prod-tf-ui.s3.amazonaws.com
```

The URL also contained AWS Signature Version 4 authentication parameters, indicating that Cisco was providing a temporary, signed download link.

## 3. Trying a VPN

I tried using a VPN to see whether changing my network route would improve the download speed.

It didn't. The download remained extremely slow.

I decided to try a command-line download manager instead.

## 4. Installing aria2

I chose `aria2`, a lightweight command-line download utility that supports parallel downloads and download resumption.

I installed it using:

```bash
sudo apt update
sudo apt install aria2 -y
```

## 5. Downloading with aria2

I used the following command:

```bash
aria2c -c -x 8 -s 8 -k 1M \
--file-allocation=none \
-o Cybersecurity_Lab_VM_Workstation.ova \
'PASTE_DOWNLOAD_URL_HERE'
```

### Understanding the command

| Option | Function |
|---|---|
| `-c` | Resumes interrupted downloads |
| `-x 8` | Allows up to 8 connections per server |
| `-s 8` | Splits the download into 8 segments |
| `-k 1M` | Sets the minimum split size |
| `--file-allocation=none` | Disables file pre-allocation |
| `-o` | Specifies the output filename |

**Important:** The download URL must be enclosed in single quotation marks.

My first attempt failed because the URL contained ampersands (`&`), which Bash interprets as special shell operators. Without quotation marks, parts of the URL were interpreted as separate commands.

## 6. The Result

After correcting the command and running aria2 again, the download speed improved significantly.

I was able to download the Cisco lab VM much faster than I could through Chrome.

The improvement demonstrated the usefulness of parallel downloading when the server supports HTTP range requests.

## Conclusion

This experience taught me a practical way to troubleshoot slow downloads on Linux.

I learned how to:

- Test network connectivity using `ping`.
- Identify the actual file-hosting endpoint.
- Work with temporary AWS signed URLs.
- Install and use aria2.
- Understand how Bash handles special characters.
- Download large files using parallel connections.

**Environment:** Ubuntu 22.04 LTS  
**Tools:** Bash, Google Chrome, ping, VPN and aria2  
**File:** Cisco Cybersecurity Lab VM Workstation (`.ova`)

