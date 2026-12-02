## Running the Calculator

### Prerequisites
- Python 3 installed.

### How to Run
Run the calculator using:

./run.sh

### Example Test
First number: 6
Operator: *
Second number: 7
Result: 42.0

### Stopping the Calculator
Press Ctrl+C to stop the program.

## Automated Testing

The calculator uses pytest for automated testing.

### Setting Up the Testing Environment

On university lab computers:
	source /opt/python-venv/sccm-4910/bin/activate

Alternatively, install the testing dependency in your own virtual environment:
	pip install -r requirements-dev.txt

### Running the Quality Gate
	./check.sh

The expected result is seven passing tests and the message QUALITY GATE PASSED.
An exit status of 0 indicates success. A non-zero exit status indicates that a check has failed.
