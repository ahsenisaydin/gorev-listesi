import json
import os
import tkinter as tk
from tkinter import messagebox, simpledialog

DOSYA_ADI = "gorevler.json"
gorevler = []


def gorevleri_yukle():
    if os.path.exists(DOSYA_ADI):
        with open(DOSYA_ADI, "r", encoding="utf-8") as dosya:
            return json.load(dosya)
    return []


def gorevleri_kaydet():
    with open(DOSYA_ADI, "w", encoding="utf-8") as dosya:
        json.dump(gorevler, dosya, ensure_ascii=False, indent=4)


def listeyi_yenile():
    liste.delete(0, tk.END)
    for i, gorev in enumerate(gorevler):
        if gorev["tamamlandi"]:
            liste.insert(tk.END, f"  ✔  {gorev['baslik']}")
            liste.itemconfig(i, fg="#9e9e9e")
        else:
            liste.insert(tk.END, f"  ○  {gorev['baslik']}")
            liste.itemconfig(i, fg="#212121")

    biten = sum(1 for g in gorevler if g["tamamlandi"])
    durum_etiketi.config(text=f"{biten} / {len(gorevler)} görev tamamlandı")


def gorev_ekle(event=None):
    baslik = giris.get().strip()
    if baslik == "":
        messagebox.showwarning("Uyarı", "Görev adı boş olamaz.")
        return
    gorevler.append({"baslik": baslik, "tamamlandi": False})
    gorevleri_kaydet()
    giris.delete(0, tk.END)
    listeyi_yenile()


def gorev_tamamla():
    secililer = liste.curselection()
    if len(secililer) == 0:
        messagebox.showinfo("Bilgi", "Önce listeden görev seç.\n(Birden fazla seçmek için Ctrl tuşuna basılı tut.)")
        return
    for index in secililer:
        gorevler[index]["tamamlandi"] = True
    gorevleri_kaydet()
    listeyi_yenile()


def gorev_duzenle():
    secililer = liste.curselection()
    if len(secililer) != 1:
        messagebox.showinfo("Bilgi", "Düzenlemek için tek bir görev seç.")
        return
    index = secililer[0]
    eski = gorevler[index]["baslik"]
    yeni = simpledialog.askstring("Görevi düzenle", "Yeni ad:", initialvalue=eski)
    if yeni is None:
        return
    yeni = yeni.strip()
    if yeni == "":
        messagebox.showwarning("Uyarı", "Görev adı boş olamaz.")
        return
    gorevler[index]["baslik"] = yeni
    gorevleri_kaydet()
    listeyi_yenile()


def gorev_sil():
    secililer = liste.curselection()
    if len(secililer) == 0:
        messagebox.showinfo("Bilgi", "Önce silinecek görev(ler)i seç.")
        return
    if not messagebox.askyesno("Onay", f"{len(secililer)} görev silinsin mi?"):
        return
    for index in reversed(secililer):
        gorevler.pop(index)
    gorevleri_kaydet()
    listeyi_yenile()


pencere = tk.Tk()
pencere.title("Görev Listesi")
pencere.geometry("440x560")
pencere.configure(bg="#f5f5f5")

baslik_etiketi = tk.Label(
    pencere, text="📝 Görev Listesi",
    font=("Segoe UI", 20, "bold"), bg="#f5f5f5", fg="#333333"
)
baslik_etiketi.pack(pady=(15, 5))

durum_etiketi = tk.Label(pencere, text="", font=("Segoe UI", 10), bg="#f5f5f5", fg="#666666")
durum_etiketi.pack()

ust_cerceve = tk.Frame(pencere, bg="#f5f5f5")
ust_cerceve.pack(padx=20, pady=15, fill="x")

giris = tk.Entry(ust_cerceve, font=("Segoe UI", 12), relief="solid", bd=1)
giris.pack(side="left", fill="x", expand=True, ipady=6)
giris.bind("<Return>", gorev_ekle)

ekle_butonu = tk.Button(
    ust_cerceve, text="+ Ekle", command=gorev_ekle,
    bg="#4caf50", fg="white", activebackground="#388e3c", activeforeground="white",
    font=("Segoe UI", 11, "bold"), relief="flat", padx=14, cursor="hand2"
)
ekle_butonu.pack(side="left", padx=(8, 0), ipady=4)

liste_cerceve = tk.Frame(pencere, bg="#f5f5f5")
liste_cerceve.pack(padx=20, fill="both", expand=True)

kaydirma = tk.Scrollbar(liste_cerceve)
kaydirma.pack(side="right", fill="y")

liste = tk.Listbox(
    liste_cerceve, font=("Segoe UI", 13), selectmode=tk.EXTENDED,
    bg="white", relief="solid", bd=1, activestyle="none",
    selectbackground="#bbdefb", selectforeground="#0d47a1",
    yscrollcommand=kaydirma.set
)
liste.pack(side="left", fill="both", expand=True)
kaydirma.config(command=liste.yview)

alt_cerceve = tk.Frame(pencere, bg="#f5f5f5")
alt_cerceve.pack(padx=20, pady=15, fill="x")


def buton_yap(yazi, komut, renk, koyu_renk):
    return tk.Button(
        alt_cerceve, text=yazi, command=komut,
        bg=renk, fg="white", activebackground=koyu_renk, activeforeground="white",
        font=("Segoe UI", 11, "bold"), relief="flat", cursor="hand2"
    )


tamamla_butonu = buton_yap("✔ Tamamla", gorev_tamamla, "#2196f3", "#1976d2")
duzenle_butonu = buton_yap("✎ Düzenle", gorev_duzenle, "#ff9800", "#f57c00")
sil_butonu = buton_yap("🗑 Sil", gorev_sil, "#f44336", "#d32f2f")

tamamla_butonu.pack(side="left", expand=True, fill="x", padx=3, ipady=6)
duzenle_butonu.pack(side="left", expand=True, fill="x", padx=3, ipady=6)
sil_butonu.pack(side="left", expand=True, fill="x", padx=3, ipady=6)

gorevler = gorevleri_yukle()
listeyi_yenile()
giris.focus()
pencere.mainloop()
