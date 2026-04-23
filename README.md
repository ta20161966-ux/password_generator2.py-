import tkinter as tk
from tkinter import ttk, messagebox
import random
import string
import json
import os

# --- Настройки ---
HISTORY_FILE = "password_history.json"
MIN_LENGTH = 4
MAX_LENGTH = 32

# --- Функции ---
def load_history():
    if os.path.exists(HISTORY_FILE):
        with open(HISTORY_FILE, "r") as f:
            return json.load(f)
    return []

def save_history(history):
    with open(HISTORY_FILE, "w") as f:
        json.dump(history, f)

def generate_password():
    length = length_slider.get()
    use_digits = digits_var.get()
    use_letters = letters_var.get()
    use_special = special_var.get()

    if length < MIN_LENGTH or length > MAX_LENGTH:
        messagebox.showerror("Ошибка", f"Длина должна быть от {MIN_LENGTH} до {MAX_LENGTH}")
        return

    chars = ""
    if use_digits: chars += string.digits
    if use_letters: chars += string.ascii_letters
    if use_special: chars += string.punctuation

    if not chars:
        messagebox.showerror("Ошибка", "Выберите хотя бы один тип символов")
        return

    password = ''.join(random.choices(chars, k=length))
    password_entry.delete(0, tk.END)
    password_entry.insert(0, password)

    # Сохраняем в историю
    history = load_history()
    history.append(password)
    save_history(history)
    update_history_table()

def update_history_table():
    for i in history_tree.get_children():
        history_tree.delete(i)
    history = load_history()
    for p in history:
        history_tree.insert("", "end", values=(p,))

def clear_history():
    if messagebox.askyesno("Очистить историю", "Удалить всю историю паролей?"):
        save_history([])
        update_history_table()

# --- Главное окно ---
root = tk.Tk()
root.title("Генератор случайных паролей")
root.geometry("600x500")

# --- Виджеты ---
tk.Label(root, text="Длина пароля:").pack(pady=5)
length_slider = tk.Scale(root, from_=MIN_LENGTH, to=MAX_LENGTH, orient=tk.HORIZONTAL)
length_slider.set(12)
length_slider.pack(pady=5)

options_frame = tk.Frame(root)
options_frame.pack(pady=10)

digits_var = tk.BooleanVar(value=True)
letters_var = tk.BooleanVar(value=True)
special_var = tk.BooleanVar(value=True)

tk.Checkbutton(options_frame, text="Цифры", variable=digits_var).grid(row=0, column=0, padx=5)
tk.Checkbutton(options_frame, text="Буквы", variable=letters_var).grid(row=0, column=1, padx=5)
tk.Checkbutton(options_frame, text="Спецсимволы", variable=special_var).grid(row=0, column=2, padx=5)

generate_btn = tk.Button(root, text="Сгенерировать", command=generate_password)
generate_btn.pack(pady=10)

password_entry = tk.Entry(root, width=40)
password_entry.pack(pady=5)

history_frame = tk.LabelFrame(root, text="История паролей")
history_frame.pack(pady=10, fill="both", expand=True)

history_tree = ttk.Treeview(history_frame, columns=("Пароль",), show="headings")
history_tree.heading("Пароль", text="Пароль")
history_tree.pack(fill="both", expand=True)

clear_btn = tk.Button(root, text="Очистить историю", command=clear_history)
clear_btn.pack(pady=5)

# Загрузка истории при старте
update_history_table()

root.mainloop()
