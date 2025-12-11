# automation-starter-kit
A clean, modular and recruiter-friendly starter kit for business automation workflows using Python. Includes basic structure for reminders, reports, messaging and task scheduling.
from workflows.reminder import send_reminder
from workflows.daily_report import generate_report

def main():
    print("Running automation starter kit...")

    # Example workflow calls
    send_reminder()
    generate_report()

if __name__ == "__main__":
    main()
