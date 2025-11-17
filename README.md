# raspipg

Automated PostgreSQL installer and tuner for Raspberry Pi. This tool simplifies the installation and optimization of PostgreSQL on Raspberry Pi devices, providing tailored configurations based on your hardware specifications.

## Features

- **Automatic Detection**: Detects your Raspberry Pi model and available RAM to recommend optimal settings.
- **Tuning Profiles**: Choose from three predefined tuning profiles (Light, Medium, Heavy) optimized for different workloads and hardware capabilities.
- **User and Database Setup**: Automatically creates an 'airflow' user and database for quick setup.
- **Service Management**: Starts and enables PostgreSQL service for seamless operation.
- **Debian Package**: Distributed as a Debian package for easy installation on Debian-based systems.

## Quick Start

Install raspipg using apt:

```bash
sudo apt update
sudo apt install raspipg
```

The installer will:
- Detect your Raspberry Pi model and RAM
- Prompt you to select a tuning profile (Light / Medium / Heavy)
- Create an 'airflow' user and database
- Start and enable the PostgreSQL service

## Tuning Profiles

- **Light**: Optimized for low-resource devices with minimal RAM. Suitable for basic applications and development.
- **Medium**: Balanced configuration for moderate workloads on standard Raspberry Pi models.
- **Heavy**: High-performance settings for resource-intensive applications on powerful Raspberry Pi variants.

The profiles adjust PostgreSQL configuration parameters such as shared buffers, work memory, and connection limits based on your hardware.

## Building from Source

To build the Debian package from source:

1. Install build dependencies:
   ```bash
   sudo apt install devscripts debhelper
   ```

2. Build the package:
   ```bash
   make build
   ```

3. Install the generated .deb file:
   ```bash
   sudo apt install ./../raspipg_1.0.0-1_all.deb
   ```

## Hosting an APT Repository

To host your own APT repository for distribution:

1. Push the source tree to GitHub.
2. Set up GitHub Pages with reprepro to create an APT repository.
3. Users can then install via:
   ```bash
   echo "deb [trusted=yes] https://yourusername.github.io/raspipg-apt ./" | sudo tee /etc/apt/sources.list.d/raspipg.list
   sudo apt update && sudo apt install raspipg
   ```

## License

This project is licensed under the MIT License. See the LICENSE file for details.