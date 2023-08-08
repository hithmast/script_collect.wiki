Welcome to the script_collect wiki!
# Th3 Collect0r

**Version:** v1.0.1

**Authors:** Mohamed Ashraf & Ali Emara

Th3 Collect0r is a tool designed for scanning a list of domains for security vulnerabilities using various external tools and custom Nuclei templates. It automates the process of running multiple scanning tools, aggregates the results, and generates an HTML report for further analysis. Th3 Collect0r supports parallel processing to speed up the scanning process and provides options for customization.

## Usage

To use Th3 Collect0r, follow the instructions below:

1. Clone the repository and navigate to the tool's directory:

   ```sh
   git clone https://github.com/username/th3-collect0r.git
   cd th3-collect0r
   ```

2. Ensure you have the required tools (e.g., `waybackurls`, `gau`, `katana`, `hakrawler`, and `nuclei`) installed and available in your system's `PATH`.

3. Run the tool with the desired options:

   ```sh
   go run th3collect0r.go -f FILE_PATH [OPTIONS]
   ```

   Example:
   ```sh
   go run th3collect0r.go -f domains.txt -p 4 -nf "-t cves.yaml" -t1 custom-template1.yaml -t2 custom-template2.yaml
   ```

## Options

- `-f FILE_PATH`: Path to the file containing a list of domains to process.
- `-p PARALLEL`: Number of processes to run in parallel using GNU Parallel. Default: 4.
- `-nf FLAGS`: Custom Nuclei flags to use for all scans.
- `-t1 TEMPLATE`: Specify the custom Nuclei template for the first scan. Default: `/fuzzing-templates/lfi`.
- `-t2 TEMPLATE`: Specify the custom Nuclei template for the second scan. Default: `/fuzzing-templates/xss/reflected-xss.yaml`.
- `-t3 TEMPLATE`: Specify the custom Nuclei template for the third scan. Default: `/fuzzing-templates/sqli/error-based.yaml`.
- `-t4 TEMPLATE`: Specify the custom Nuclei template for the fourth scan. Default: `/fuzzing-templates/redirect`.
- `-t5 TEMPLATE`: Specify the custom Nuclei template for the fifth scan. Default: `/fuzzing-templates/ssrf`.
- `-tp TEMPLATES_PATH`: Path to the custom Nuclei templates. Default: `/fuzzing-templates/`.
- `-h`, `--help`: Print usage information and available options.

## Features

- Automatically collects URLs from various sources using external tools (`waybackurls`, `gau`, `katana`, and `hakrawler`).
- Runs Nuclei scans with customizable templates and flags.
- Generates an HTML report with detailed scan results for each domain and template.

## Notes

- Ensure you have proper authorization to perform security scans on the provided domains.
- Customize and extend the tool by modifying the templates and adding new ones to the `fuzzing-templates` directory.

## Acknowledgments

Th3 Collect0r is a collaborative effort by Mohamed Ashraf and Ali Emara. We appreciate the community's support and contributions to enhance the tool's capabilities.

**Disclaimer:** Use this tool responsibly and in accordance with applicable laws and regulations. The authors of Th3 Collect0r are not responsible for any misuse or damage caused by the tool. Always obtain proper authorization before conducting security scans on any target.

For more information and updates, visit the official repository: [https://github.com/hithmast/script_collect](https://github.com/ElcapitanoO7x/script_collect)