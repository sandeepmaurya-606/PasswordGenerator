import random
import string

def generate_strong_password(length):
    if length < 4:
        raise ValueError("Password length at least 4 honi chahiye strong password ke liye.")

    letters = string.ascii_letters
    digits = string.digits
    symbols = string.punctuation

    # Kam se kam ek-ek character
    password_chars = [
        random.choice(letters),
        random.choice(digits),
        random.choice(symbols),
    ]

    # remaining characters random from all
    all_chars = letters + digits + symbols
    remaining_length = length - len(password_chars)

    password_chars += [random.choice(all_chars) for _ in range(remaining_length)]

    # shuffle so pattern na dikhe
    random.shuffle(password_chars)

    return ''.join(password_chars)

if __name__ == "__main__":
    try:
        length = int(input("Enter password length: "))
        pwd = generate_strong_password(length)
        print("Your strong password is:", pwd)
    except ValueError as e:
        print("Error:", e)
