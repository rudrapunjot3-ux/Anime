# Anime
import random, tkinter as tk   def build():     n = e.get() or "Hero"     p = random.randint(8000, 99999)     r = random.choice(["S-Rank", "God-Tier"])     t.delete("1.0", tk.END)     t.insert("1.0", f"Name: {n}\nRank: {r}\nPower: {p:,}")   r = tk.Tk() r.title("Anime Stats") e = tk.Entry(r) e.pack() tk.Button(r, text="Awaken", command=build)
