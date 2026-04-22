import streamlit as st

st.title("Pendaftaran Mahasiswa Baru")
st.subheader("STIH Jenderal Sudirman Lumajang")

nama = st.text_input("Nama lengkap")
umur = st.text_input("Umur")
asal = st.text_input("Asal sekolah")
jurusan = st.text_input("Jurusan pilihan")

nilai = 0

st.write("### Jawab pertanyaan ya ngab 😎")

if st.radio("1. Siap kuliah serius?", ["ya", "tidak"]) == "ya":
    nilai += 20

if st.radio("2. Suka debat?", ["ya", "tidak"]) == "ya":
    nilai += 20

if st.radio("3. Ngerti dasar hukum?", ["ya", "tidak"]) == "ya":
    nilai += 20

if st.radio("4. Siap baca buku tebel?", ["ya", "tidak"]) == "ya":
    nilai += 20

if st.radio("5. Niat kuliah?", ["niat", "ikut"]) == "niat":
    nilai += 20

if st.button("Submit"):
    st.write("### Hasil")
    st.write("Nama:", nama)
    st.write("Nilai:", nilai)

    if nilai >= 80:
        st.success("LULUS NGAB 🎉")
    elif nilai >= 50:
        st.warning("Cadangan 🗿")
    else:
        st.error("Belum lolos 😔")
