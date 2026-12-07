# SDG 7: Break-Even Panel Surya
---
*Projek Metode Numerik*

Mencari *Break-Even* Point dari panel surya menggunakan metode numerik *bisection* dengan \[sumber  data\] sebagai sumber data.

### Untuk Kontributor
---
Untuk *set-up* pertama kali setelah `git clone`, jalankan *code block* berikut:
```bash
python -m venv .venv
.venv\Scripts\activate             # untuk Linux/Mac: source .venv/bin/activate
pip install -r requirements.txt    # install jupyterlab, nbstripout, nbdime, jupytext
nbstripout --install               # exclude output dari commit
nbdime config-git --enable         # agar diff dan merge bisa dibaca
```

Untuk menjalankan *Notebook Python*-nya: `jupyter lab`.

Untuk aktivasi *virtual environment* (agar bisa menjalankan `jupyter lab` dll.): `.venv\Scripts\activate`.
Untuk de-aktivasi (menghilangkan `(.venv)` dari terminal): `deactivate`.