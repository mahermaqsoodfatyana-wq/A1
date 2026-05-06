# Cybersecurity Streamlit Web App Files

## `app.py`

```python
import streamlit as st
import re
import random
import string

# Page settings
st.set_page_config(page_title="Cyber Security Toolkit", page_icon="🔐", layout="centered")

st.title("🔐 Cyber Security Toolkit")
st.write("A beginner-friendly cybersecurity web app for password security and awareness.")

# ---------------- PASSWORD STRENGTH CHECKER ----------------
st.header("Password Strength Checker")
password = st.text_input("Enter your password", type="password")

def check_strength(password):
    score = 0
    feedback = []

    if len(password) >= 8:
        score += 1
    else:
        feedback.append("Password should be at least 8 characters long.")

    if re.search(r"[A-Z]", password):
        score += 1
    else:
        feedback.append("Add at least one uppercase letter.")

    if re.search(r"[0-9]", password):
        score += 1
    else:
        feedback.append("Include at least one number.")

    if re.search(r"[!@#$%^&*(),.?\":{}|<>]", password):
        score += 1
    else:
        feedback.append("Use at least one special character.")

    return score, feedback

if password:
    score, feedback = check_strength(password)

    if score <= 2:
        st.error("Weak Password")
    elif score == 3:
        st.warning("Moderate Password")
    else:
        st.success("Strong Password")

    if feedback:
        st.subheader("Suggestions:")
        for item in feedback:
            st.write(f"- {item}")

# ---------------- PASSWORD GENERATOR ----------------
st.header("Secure Password Generator")
length = st.slider("Select password length", min_value=8, max_value=32, value=12)

if st.button("Generate Secure Password"):
    characters = string.ascii_letters + string.digits + string.punctuation
    generated_password = ''.join(random.choice(characters) for _ in range(length))
    st.code(generated_password)

# ---------------- CYBERSECURITY TIPS ----------------
st.header("Cybersecurity Tips")
st.markdown("""
- Use strong and unique passwords.
- Enable two-factor authentication (2FA).
- Avoid clicking suspicious links.
- Keep software updated.
- Never share sensitive information online.
""")

st.caption("Created using Python + Streamlit + GitHub")
```

---

## `requirements.txt`

```txt
streamlit
```
