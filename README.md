# MC-MED Physiological Signal Metadata Extractor

A Python tool for extracting metadata information of synchronized physiological signals from the [MC-MED dataset](https://physionet.org/content/mc-med/1.0.0/) on PhysioNet.

## Dataset

The MC-MED (Multimodal Clinical Monitoring in the Emergency Department) dataset is hosted on PhysioNet. This codse extracts metadata from waveform header files (`.hea`) for the following physiological signals:

- **II** - Lead II ECG signal
- **Pleth** - Photoplethysmography (PPG) signal
- **Resp** - Respiratory signal

📎 Dataset Link: https://physionet.org/content/mc-med/1.0.0/

## Features

- 🔐 Automated PhysioNet login and authentication
- 📥 Batch download of `.hea` header files
- ⚡ **Multi-threaded processing** using `ThreadPoolExecutor` for faster extraction
- 📊 Export signal metadata (sampling frequency, duration, timestamps, etc.) to CSV format


## Usage

### ⚠️ Important: Replace Credentials

Before running, you **MUST** replace the placeholder credentials in the notebook with your own PhysioNet account:

```python
self.username = 'YOUR_PHYSIONET_USERNAME'  # Replace with your username
self.password = 'YOUR_PHYSIONET_PASSWORD'  # Replace with your password
```

> You need to create a PhysioNet account and sign the data use agreement for MC-MED dataset first.

### Running the Code

```python
from analyze_mcmed import PhysioNetSignalProcessor, process_and_save

# Initialize processor
processor = PhysioNetSignalProcessor(data_dir="./data")

# Download RECORDS files first
processor.download_records_files()

# Process signals with multi-threading
dataframes = processor.process_signals_multithreaded(
    signal_types={'II', 'Pleth', 'Resp'},  # Choose signal types
    max_workers=8,                          # Number of threads
    pre_download_hea=False
)

# Save results to CSV
process_and_save(dataframes, output_dir="./", output_prefix="mcmed")
```

## 💡 Recommendation: Run on Kaggle

**recommend** running this notebook on [Kaggle](https://www.kaggle.com/) for  **Better network connectivity** and **Free CPU resources**

It takes about 50 mins to get the mcmed_resp.csv and mcmed_ii.csv. For PPG csv, it takes about four hoursto generated, the process can be terminated early.

For PPG CSV:
- Generation takes approximately **4 hours**
- You can terminate the process once the CSV file is generated (no need to wait for `.hea` file downloads to complete)
- After termination, allow **a few minutes** for Kaggle to compress and package the output files


## Output

The tool generates CSV files containing signal metadata:

- `mcmed_ii.csv` - Lead II ECG signal metadata
- `mcmed_pleth.csv` - Pleth signal metadata
- `mcmed_resp.csv` - Respiratory signal metadata

Each CSV contains:
| Field | Description |
|-------|-------------|
| `csn` | Case study number |
| `segment_number` | Segment identifier |
| `sampling_freq` | Sampling frequency (Hz) |
| `num_samples` | Number of samples |
| `start_time` | Signal start timestamp |
| `end_time` | Signal end timestamp |
| `signal_type` | Type of physiological signal |
| `file_path` | Path to the header file |


## License

Please refer to the [MC-MED dataset license](https://physionet.org/content/mc-med/1.0.0/) on PhysioNet for data usage terms.
