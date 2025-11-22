# Dev Env installation steps (Darwin)

## Install `rustup`

- curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

## Install pre-requisites


### Steps from: [https://github.com/esp-rs/esp-idf-template#prerequisites](https://github.com/esp-rs/esp-idf-template#prerequisites)

- `brew install cmake ninja dfu-util cmake-docs`

### Get latest `espressif/esp-idf` release from Github

Move to the wanted directory and run:

```bash
# Recommended to use `git config --global submodule.fetchJobs 10` or higher for faster cloning
ESP_IDF_LATEST_RELEASE=$(curl -s https://api.github.com/repos/espressif/esp-idf/releases/latest | jq -r '.tag_name')
git clone -b ${ESP_IDF_LATEST_RELEASE} --recursive https://github.com/espressif/esp-idf.git esp-idf
cd esp-idf/
unset ESP_IDF_LATEST_RELEASE
./install.sh esp32s3 (include other boards here separated by commas)
```