import streamlit as st
import random

# Title
st.title("🏥 AI-Based Hospital Crowd Control & Disease Prediction System")
st.write("This AI system helps patients know their possible disease and the right doctor before visiting the hospital.")

# --- Patient Info Section ---
st.header("🧍‍ Patient Information")
name = st.text_input("Enter your name")
age = st.number_input("Enter your age", min_value=1, max_value=120)
gender = st.selectbox("Select Gender", ["Male", "Female", "Other"])

# --- Symptoms Input ---
st.header("🤒 Symptoms Checker")
symptoms = st.text_area("Enter your symptoms (comma-separated)", 
                        placeholder="e.g., fever, cough, sore throat")

# --- Sample Disease Prediction Logic ---
def predict_disease(symptom_text):
    symptom_text = symptom_text.lower()

    if "fever" in symptom_text and "cough" in symptom_text:
        return "Flu"
    elif "chest pain" in symptom_text or "shortness of breath" in symptom_text:
        return "Heart Disease"
    elif "headache" in symptom_text and "nausea" in symptom_text:
        return "Migraine"
    elif "stomach pain" in symptom_text or "vomiting" in symptom_text:
        return "Food Poisoning"
    elif "back pain" in symptom_text or "joint pain" in symptom_text:
        return "Arthritis"
    else:
        return "General Checkup"

# --- Doctor Suggestion ---
doctor_data = {
    "Flu": ("Dr. Meera Sharma (Physician)", "Room 101"),
    "Heart Disease": ("Dr. Rakesh Kumar (Cardiologist)", "Room 202"),
    "Migraine": ("Dr. Aditi Verma (Neurologist)", "Room 303"),
    "Food Poisoning": ("Dr. Kunal Singh (Gastroenterologist)", "Room 404"),
    "Arthritis": ("Dr. Priya Nair (Orthopedic)", "Room 505"),
    "General Checkup": ("Dr. Suresh Patel (General Physician)", "Room 606")
}

# --- Prediction Button ---
if st.button("🔍 Predict Disease"):
    if not name or not symptoms.strip():
        st.warning("⚠️ Please enter your name and symptoms before prediction.")
    else:
        disease = predict_disease(symptoms)
        doctor, room = doctor_data.get(disease, ("General Physician", "Room 100"))
        
        st.success(f"🧠 **Predicted Disease:** {disease}")
        st.info(f"👨‍⚕️ **Recommended Doctor:** {doctor}")
        st.write(f"🏢 **Room Number:** {room}")
        st.write("---")
        st.write(f"🧾 Patient Name: {name}")
        st.write(f"🎂 Age: {age}")
        st.write(f"⚧ Gender: {gender}")

# --- Footer ---
st.markdown("---")
st.caption("🤖 Created by AI | This app is for educational purposes and not a medical diagnosis tool.")
