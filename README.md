import streamlit as st
import os
import zipfile
import pytesseract
from pdf2image import convert_from_bytes
from PIL import Image
import re
import tempfile

# ⚠️ MODIFIEZ CE CHEMIN SELON VOTRE INSTALLATION
pytesseract.pytesseract.tesseract_cmd = r"C:\Program Files\Tesseract-OCR\tesseract.exe"

st.title("Application OCR - Extraction et Renommage Automatique")

uploaded_file = st.file_uploader("Importer un PDF scanné", type=["pdf"])

if uploaded_file is not None:
    st.success("Fichier chargé avec succès")

    images = convert_from_bytes(uploaded_file.read(), dpi=300)

    temp_dir = tempfile.mkdtemp()
    output_files = []

    for i, image in enumerate(images):
        width, height = image.size

        # Zone haut gauche (à ajuster si nécessaire)
        zone = image.crop((0, 0, width * 0.4, height * 0.2))

        text = pytesseract.image_to_string(zone, lang="fra")

        # Nettoyage du texte
        clean_text = re.sub(r'[^A-Za-z0-9_-]', '', text.strip())

        if not clean_text:
            clean_text = "FICHE"

        filename = f"{str(i+1).zfill(3)}_{clean_text}.pdf"
        file_path = os.path.join(temp_dir, filename)

        image.save(file_path, "PDF")
        output_files.append(file_path)

    zip_path = os.path.join(temp_dir, "fichiers_renommes.zip")

    with zipfile.ZipFile(zip_path, 'w') as zipf:
        for file in output_files:
            zipf.write(file, os.path.basename(file))

    with open(zip_path, "rb") as f:
        st.download_button(
            label="Télécharger les fichiers renommés",
            data=f,
            file_name="fichiers_renommes.zip",
            mime="application/zip"
        )

    st.success("Traitement terminé avec succès.")
