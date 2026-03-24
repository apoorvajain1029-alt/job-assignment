# job-assignment
# Registration Page Automation

Automated tests for the registration page using Python, Selenium, and pytest.

## Setup
1. Clone the repository
2. Create virtual environment: `python -m venv venv`
3. Activate: `source venv/bin/activate` (Windows: `venv\Scripts\activate`)
4. Install dependencies: `pip install -r requirements.txt`

## Run Tests
`pytest --html=report.html --self-contained-html`

## Test Cases
- Valid registration
- Empty form submission
- Invalid email format
- Weak password
- Phone number <10 digits
- Terms & conditions not accepted
