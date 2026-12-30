# app.py — أداة توليد تعليق صوتي من نص
import asyncio
import tempfile
import os
import streamlit as st
import edge_tts

st.set_page_config(
    page_title="مولّد التعليق الصوتي",
    page_icon="🎙️",
    layout="centered",
)

st.title("🎙️ مولّد التعليق الصوتي")
st.caption("حوّل أي نص مكتوب إلى تعليق صوتي جاهز للمونتاج")

# الأصوات المتاحة (Edge-TTS)
VOICES = {
    "راجل مصري (Shakir)": "ar-EG-ShakirNeural",
    "ست مصرية (Salma)": "ar-EG-SalmaNeural",
    "راجل سعودي (Hamed)": "ar-SA-HamedNeural",
    "ست سعودية (Zariyah)": "ar-SA-ZariyahNeural",
}

text = st.text_area(
    "اكتب النص هنا:",
    height=180,
    placeholder="مثال: أهلاً بكم في فيديو جديد عن الذكاء الاصطناعي...",
)

col1, col2 = st.columns(2)
with col1:
    voice_label = st.selectbox("اختر الصوت:", list(VOICES.keys()))
with col2:
    rate = st.slider("سرعة الكلام", 0.5, 1.5, 1.0, 0.1)

if text.strip():
    st.caption(f"عدد الكلمات: {len(text.split())} | عدد الحروف: {len(text)}")

if st.button("🎬 ولّد الصوت", type="primary"):
    if not text.strip():
        st.warning("اكتب نص الأول.")
    else:
        with st.spinner("جاري التوليد..."):
            try:
                # تحويل سرعة الكلام إلى الصيغة المطلوبة (+0% / -10% / +20%)
                rate_str = f"{int((rate - 1) * 100):+d}%"

                async def _run():
                    communicate = edge_tts.Communicate(
                        text, VOICES[voice_label], rate=rate_str
                    )
                    tmp = tempfile.NamedTemporaryFile(
                        delete=False, suffix=".mp3"
                    )
                    await communicate.save(tmp.name)
                    return tmp.name

                audio_path = asyncio.run(_run())

                st.success("✅ تم التوليد بنجاح")
                st.audio(audio_path, format="audio/mp3")

                with open(audio_path, "rb") as f:
                    st.download_button(
                        "⬇️ تحميل الملف الصوتي",
                        f,
                        file_name="voiceover.mp3",
                        mime="audio/mpeg",
                    )

                os.unlink(audio_path)

            except Exception as e:
                st.error(f"حصل خطأ: {e}")
                streamlit>=1.30

# 🎙️ مولّد التعليق الصوتي

أداة تحوّل النص المكتوب إلى تعليق صوتي بالعربي (مصري / سعودي) جاهز للمونتاج.app.py
