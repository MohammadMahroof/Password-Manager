# 🔐 Password Manager

A simple desktop Password Manager built with Python and Tkinter. This application allows users to generate random passwords, copy them to the clipboard, and save website login credentials locally.

This project was developed as part of the **100 Days of Code: The Complete Python Pro Bootcamp** by Dr. Angela Yu (Day 29).

## 🚀 Features

- **Password Generation:** Generate passwords containing letters, numbers, and symbols.
- **Clipboard Integration:** Automatically copy generated passwords to the clipboard.
- **Credential Storage:** Save website, email/username, and password information in a local text file.
- **Input Validation:** Prevent saving records when required fields are empty.
- **Confirmation Dialog:** Confirm before saving credentials.
- **Simple GUI:** User-friendly desktop interface built with Tkinter.

## 🛠️ Technologies Used

- Python
- Tkinter
- Pyperclip
- Random module
- File Handling

## 📚 Python Concepts Practiced

- Functions and modular programming
- List comprehensions
- Lists and string manipulation
- Random selection and shuffling
- File handling (`open()`, `write()`, `with`)
- Exception-free input validation
- GUI development with Tkinter
- Clipboard integration
- Event-driven programming

## 📁 Project Structure

```text
Password-Manager/
│
├── main.py
├── logo.png
├── requirements.txt
├── README.md
└── .gitignore
```

The `data.txt` file is generated locally when credentials are saved and is excluded from version control.

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/MohammadMahroof/Password-Manager.git
```

### 2. Navigate to the project directory

```bash
cd Password-Manager
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
python main.py
```

## 💻 Usage

1. Enter a website name.
2. Enter an email address or username.
3. Click **Generate Password** to create a random password.
4. The generated password is copied to your clipboard.
5. Click **Add** to save the credentials.
6. Confirm the save operation.

## 🔮 Future Improvements

- Encrypt stored passwords.
- Add a search functionality to retrieve saved credentials.
- Implement password strength checking.
- Add duplicate website detection.
- Improve password generation using Python's `secrets` module.
- Add a master password and secure authentication.
- Replace text-file storage with SQLite.

## ⚠️ Security Notice

This is an educational project. The current implementation stores credentials in plain text. It is not suitable for storing real or sensitive passwords.

Do not commit personal credentials or the generated `data.txt` file to GitHub.

## 👨‍💻 Author

**Mohammad Mahroof Abdul Waheed**

GitHub: https://github.com/MohammadMahroof

LinkedIn: www.linkedin.com/in/mohammad-mahroof-8045553ab
