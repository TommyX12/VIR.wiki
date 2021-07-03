Welcome to the VIR wiki!

Visit a page for more details. Check out the [Basics](Basics) guide for an introduction.

## Getting Started

VIR is built
with [angular-electron](https://github.com/maximegris/angular-electron). Windows, MacOS, and Linux are all supported. Grab your binary from the [releases section](https://github.com/TommyX12/VIR/releases).

### Building the Binary Yourself

1. Clone the repository:
   ```bash
   git clone https://github.com/TommyX12/VIR.git
   ```
2. Enter the directory and install dependencies:
   ```bash
   cd VIR
   npm install
   ```
3. Build the binary:
   ```bash
   npm run electron:build
   ```
   The built binary will be in `./release`.
   - **Mac**: Go to `./release`, and open the `.dmg` file.
   - **Windows**: Go to `./release`, and open the `.exe` file.

### Development Build

To run live-reload debug build:

```bash
npm start
```
