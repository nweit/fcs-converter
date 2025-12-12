# FCS 3.2 File Converter

A robust and efficient Python library for reading, writing, and converting Flow Cytometry Standard (FCS) 3.2 files. This project provides comprehensive tools for handling flow cytometry data with support for various data formats and transformations.

## 🚀 Project Overview

The FCS 3.2 File Converter is designed to simplify the process of working with flow cytometry data files. It provides a clean, intuitive API for reading FCS files, manipulating the data, and converting between different formats while maintaining data integrity and metadata.

### Key Goals
- **Standards Compliance**: Full adherence to FCS 3.2 specification
- **Performance**: Optimized for handling large datasets efficiently
- **Flexibility**: Support for various input/output formats
- **Data Integrity**: Preserve all metadata and ensure accurate data conversion
- **Ease of Use**: Simple, intuitive API for both beginners and advanced users

## ✨ Features

### Core Functionality
- **FCS 3.2 File Reading**: Parse and extract data from FCS 3.2 files
- **Metadata Preservation**: Maintain all header information and keywords
- **Data Export**: Convert to popular formats (CSV, Excel, HDF5, Parquet)
- **Batch Processing**: Handle multiple files efficiently
- **Memory Optimization**: Stream large files without loading everything into memory

### Advanced Features
- **Data Validation**: Verify file integrity and format compliance
- **Compensation Matrix Support**: Handle spillover compensation data
- **Parameter Scaling**: Apply linear and logarithmic transformations
- **Custom Filters**: Apply data filtering and gating operations
- **Visualization Ready**: Export data in formats suitable for plotting libraries

### Supported Formats
- **Input**: FCS 2.0, FCS 3.0, FCS 3.1, FCS 3.2
- **Output**: CSV, TSV, Excel (XLSX), HDF5, Parquet, JSON

## 📦 Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Install from PyPI
```bash
pip install fcs-converter
```

### Install from Source
```bash
git clone https://github.com/nweit/fcs-converter.git
cd fcs-converter
pip install -e .
```

### Development Installation
```bash
git clone https://github.com/nweit/fcs-converter.git
cd fcs-converter
pip install -e ".[dev]"
```

### Docker Installation
```bash
docker pull nweit/fcs-converter:latest
docker run -it nweit/fcs-converter:latest
```

## 🔧 Usage Examples

### Basic File Conversion

```python
from fcs_converter import FCSConverter

# Initialize the converter
converter = FCSConverter()

# Convert a single FCS file to CSV
converter.convert('sample.fcs', 'output.csv', format='csv')

# Convert with specific parameters
converter.convert(
    input_file='sample.fcs',
    output_file='output.xlsx',
    format='excel',
    include_metadata=True,
    apply_compensation=True
)
```

### Reading FCS Files

```python
from fcs_converter import FCSReader

# Read an FCS file
reader = FCSReader('sample.fcs')

# Access data and metadata
data = reader.get_data()
metadata = reader.get_metadata()
parameters = reader.get_parameters()

print(f"Shape: {data.shape}")
print(f"Parameters: {list(parameters.keys())}")
print(f"Sample ID: {metadata.get('$SRC', 'Unknown')}")
```

### Batch Processing

```python
from fcs_converter import BatchConverter
import glob

# Process multiple files
batch_converter = BatchConverter()

# Convert all FCS files in a directory
input_files = glob.glob('data/*.fcs')
batch_converter.convert_batch(
    input_files=input_files,
    output_dir='converted/',
    output_format='csv',
    parallel=True,
    max_workers=4
)
```

### Advanced Data Manipulation

```python
from fcs_converter import FCSProcessor

processor = FCSProcessor('sample.fcs')

# Apply transformations
processor.apply_log_transform(['FSC-A', 'SSC-A'])
processor.apply_compensation()

# Filter data
processor.filter_events(min_fsc=1000, max_ssc=50000)

# Export processed data
processor.export('processed_sample.csv', format='csv')
```

### Working with Metadata

```python
from fcs_converter import FCSMetadata

# Extract and manipulate metadata
metadata = FCSMetadata('sample.fcs')

# Get specific information
acquisition_date = metadata.get_acquisition_date()
instrument = metadata.get_instrument_info()
parameters = metadata.get_parameter_info()

# Update metadata
metadata.set_keyword('$PROJ', 'My Research Project')
metadata.set_keyword('$EXP', 'Experiment 001')

# Save updated metadata
metadata.save('updated_sample.fcs')
```

## 📚 API Documentation

### FCSConverter Class

The main class for file conversion operations.

```python
class FCSConverter:
    def __init__(self, 
                 validate_input=True, 
                 preserve_precision=True,
                 chunk_size=10000):
        """
        Initialize the FCS converter.
        
        Args:
            validate_input (bool): Validate FCS file format
            preserve_precision (bool): Maintain numerical precision
            chunk_size (int): Processing chunk size for large files
        """
```

#### Methods

##### `convert(input_file, output_file, format='csv', **kwargs)`
Convert an FCS file to the specified format.

**Parameters:**
- `input_file` (str): Path to input FCS file
- `output_file` (str): Path to output file
- `format` (str): Output format ('csv', 'excel', 'hdf5', 'parquet', 'json')
- `include_metadata` (bool): Include metadata in output
- `apply_compensation` (bool): Apply compensation matrix if available
- `transform_data` (bool): Apply parameter transformations

**Returns:**
- `bool`: Success status

**Example:**
```python
success = converter.convert('input.fcs', 'output.csv', 
                          format='csv', include_metadata=True)
```

### FCSReader Class

Low-level class for reading FCS files.

```python
class FCSReader:
    def __init__(self, filename, validate=True):
        """
        Initialize FCS file reader.
        
        Args:
            filename (str): Path to FCS file
            validate (bool): Validate file format on load
        """
```

#### Methods

##### `get_data(apply_compensation=False, transform=None)`
Extract the flow cytometry data.

**Parameters:**
- `apply_compensation` (bool): Apply compensation if available
- `transform` (str): Apply transformation ('linear', 'log', 'arcsinh')

**Returns:**
- `pandas.DataFrame`: Flow cytometry data

##### `get_metadata()`
Extract file metadata and keywords.

**Returns:**
- `dict`: Metadata dictionary

##### `get_parameters()`
Get parameter information.

**Returns:**
- `dict`: Parameter details including names, ranges, and gains

### Error Handling

The library provides specific exceptions for different error conditions:

```python
from fcs_converter.exceptions import (
    FCSFormatError,
    FCSValidationError,
    FCSConversionError,
    ParameterError
)

try:
    converter.convert('invalid.fcs', 'output.csv')
except FCSFormatError as e:
    print(f"Invalid FCS format: {e}")
except FCSValidationError as e:
    print(f"Validation failed: {e}")
```

## 🛠️ Configuration

### Environment Variables

Set these environment variables to customize behavior:

```bash
export FCS_CONVERTER_CHUNK_SIZE=50000
export FCS_CONVERTER_MAX_MEMORY=2GB
export FCS_CONVERTER_TEMP_DIR=/tmp/fcs_converter
export FCS_CONVERTER_LOG_LEVEL=INFO
```

### Configuration File

Create a `fcs_converter.yaml` configuration file:

```yaml
# FCS Converter Configuration
processing:
  chunk_size: 10000
  max_memory: "1GB"
  parallel_workers: 4
  
validation:
  strict_format: true
  check_data_integrity: true
  
output:
  default_format: "csv"
  precision: 6
  include_metadata: true
  
logging:
  level: "INFO"
  file: "fcs_converter.log"
```

## 📊 Performance Guidelines

### Memory Usage
- For files > 1GB: Use streaming mode with `stream=True`
- Adjust chunk size based on available RAM
- Consider using HDF5 or Parquet for large datasets

### Processing Speed
- Enable parallel processing for batch operations
- Use appropriate data types to reduce memory footprint
- Consider data filtering early in the pipeline

### Example for Large Files
```python
# Efficient processing of large files
converter = FCSConverter(chunk_size=50000)
converter.convert(
    'large_file.fcs', 
    'output.h5', 
    format='hdf5',
    stream=True,
    compression='gzip'
)
```

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Setup
```bash
git clone https://github.com/nweit/fcs-converter.git
cd fcs-converter
pip install -e ".[dev]"
pre-commit install
```

### Running Tests
```bash
pytest tests/
pytest --cov=fcs_converter tests/  # With coverage
```

### Code Style
We use Black, isort, and flake8 for code formatting:
```bash
black fcs_converter/
isort fcs_converter/
flake8 fcs_converter/
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Flow Cytometry community for the FCS specification
- NumPy and Pandas teams for excellent data handling libraries
- All contributors who have helped improve this project

## 📞 Support

- **Documentation**: [Full documentation](https://nweit.github.io/fcs-converter/)
- **Issues**: [GitHub Issues](https://github.com/nweit/fcs-converter/issues)
- **Discussions**: [GitHub Discussions](https://github.com/nweit/fcs-converter/discussions)
- **Email**: nweit@example.com

## 🗺️ Roadmap

### Version 2.0 (Upcoming)
- [ ] Support for FCS 4.0 format
- [ ] Built-in visualization capabilities
- [ ] Integration with popular analysis tools
- [ ] Performance optimizations
- [ ] GUI application

### Future Features
- [ ] Cloud storage integration (AWS S3, Google Cloud)
- [ ] Real-time streaming processing
- [ ] Machine learning integration
- [ ] Advanced statistical analysis tools

---

**Last Updated**: December 12, 2025  
**Version**: 1.0.0  
**Python Support**: 3.8+