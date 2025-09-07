# Mini-Project

A secure, voice-authenticated diary application for logging mission reports or personal entries. This application combines speech recognition with a graphical user interface to create an immersive and secure logging experience.

## Features

- **Voice Authentication**: Unlock the application using a secret pass phrase via microphone input.
- **Secure Logging**: Store mission reports with timestamps in an encrypted text file.
- **Log Review**: View all past entries within the application interface.
- **User-Friendly Interface**: Simple Tkinter-based GUI with clear status indicators.

## Requirements

- Python 3.6+
- Compatible microphone
- Internet connection (for speech recognition)

## Installation

1. Clone this repository:
```bash
git clone https://github.com/your-username/mission-log-system.git
cd mission-log-system
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

The `requirements.txt` file should contain:
```
SpeechRecognition==3.10.0
PyAudio==0.2.11
```

## Usage

1. Run the application:
```bash
python mission_log_app.py
```

2. Click "Authenticate (Voice)" and speak the pass phrase when prompted (default: "open diary")

3. Once authenticated, you can:
   - Add new mission reports via "Log New Report"
   - Review past entries via "Review Logs"

4. Exit the application using the "Exit" button

## Configuration

You can customize the following aspects of the application:

- **Pass Phrase**: Modify the `PASS_PHRASE` variable in the code to change the authentication phrase
- **Log File**: Change the `MISSION_LOG_FILE` variable to specify a different storage location

## File Structure

```
mission-log-system/
├── mission_log_app.py  # Main application file
├── agent_logs.txt      # Generated log file (after first use)
├── requirements.txt    # Python dependencies
└── README.md          # This file
```

## Troubleshooting

### Common Issues

1. **Microphone not working**:
   - Ensure your microphone is properly connected
   - Check system audio settings to confirm the microphone is enabled

2. **Speech recognition errors**:
   - Verify you have an active internet connection
   - Speak clearly and at a moderate volume

3. **Dependency installation issues**:
   - On Windows, you may need to install Microsoft Visual C++ Redistributable for PyAudio
   - On Linux, you may need to install portaudio development files: `sudo apt-get install portaudio19-dev`

## Security Notes

- The authentication phrase is stored in plain text in the source code
- Logs are stored in a plain text file without encryption
- For enhanced security, consider implementing additional encryption measures

## License

This project is open source and available under the MIT License.

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to check issues page if you want to contribute.

## Support

If you have any questions or need help with setup, please open an issue in the GitHub repository.
