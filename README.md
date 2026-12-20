Simple Authentication

correct_username = "admin"
02 correct_password = "12345"
03 username = input("Enter username: ")
04 password = input("Enter password: ")
5
0 if username == correct_username and password == correct_password:
06 print("Login successful!")
07 print("Welcome,", username)
08 else:
09 print("Login failed!")
10 print("Incorrect username or password.")


hashing + salt

import hashlib
import os

password = input("Enter password: ")
salt = os.urandom(16)
hashed = hashlib.sha256(salt + password.encode()).hexdigest()

print("\nSalt:", salt.hex())
print("Hashed password:", hashed)
# Login verification
login = input("\nEnter password again: ")
check = hashlib.sha256(salt + login.encode()).hexdigest()

if check == hashed:
    print("Login successful!")
else:
    print("Wrong password!")

MFA19919191
import hmac, hashlib, struct, time, base64

USERNAME, PASSWORD = "student", "12345"
SECRET_KEY = "JBSWY3DPEHPK3PXP"

def totp():
    key = base64.b32decode(SECRET_KEY)
    msg = struct.pack(">Q", int(time.time()) // 30)
    h = hmac.new(key, msg, hashlib.sha1).digest()
    n = struct.unpack(">I", h[h[-1] & 15:][:4])[0] & 0x7FFFFFFF
    return str(n % 1000000).zfill(6)

print("=== MFA Login ===")
u, p = input("Username: "), input("Password: ")

if u == USERNAME and p == PASSWORD:
    print("Password: Correct")
    print("Test OTP:", totp()) # Classroom testing only
    otp = input("Enter OTP: ")
    print("Login successful. Access granted." if hmac.compare_digest(otp, totp())
          else "Invalid OTP. Access denied.")
else:
    print("Invalid username or password. Access denied.")
