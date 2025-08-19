# Phone-Screen-Locker
it's a simple phone screen locker that requires a password to unlock.

import time  # used to pause the program

correct_password = "Locksmith001"
attempts = 0

while True:  
    password = input("Enter Password: ")
  
    if password == correct_password:
        print("✅ Logging You In...")
        print("🔓 You Are Now Logged In!")
        break  # stop the loop if password is correct

    else:
        attempts += 1
        print("❌ Incorrect Password. Please Try Again.")

        if attempts >= 3:  
            print("⏳ Too many attempts! Locked for 15 seconds...")
            time.sleep(15)   # wait for 15 seconds
            attempts = 0     # reset attempts after lockout



  
