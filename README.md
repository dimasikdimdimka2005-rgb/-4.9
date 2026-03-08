from tkinter import *

def calculate():
    x = float(entry_x.get())
    p = float(entry_p.get())
    a = float(entry_a.get())

    n = 0

    while x < a:
        x = x + x * p / 100
        n = n + 1

    label_result.config(text="Кількість років: " + str(n))

window = Tk()
window.title("Банківський вклад")

Label(window, text="Сума вкладу (x)").grid(row=0, column=0)
Label(window, text="Відсоток (p)").grid(row=1, column=0)
Label(window, text="Потрібна сума (a)").grid(row=2, column=0)

entry_x = Entry(window)
entry_p = Entry(window)
entry_a = Entry(window)

entry_x.grid(row=0, column=1)
entry_p.grid(row=1, column=1)
entry_a.grid(row=2, column=1)

Button(window, text="Обчислити", command=calculate).grid(row=3, column=0, columnspan=2)

label_result = Label(window, text="")
label_result.grid(row=4, column=0, columnspan=2)

window.mainloop()
