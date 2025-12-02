# Hangman-2.12.25
import random
import string

WORD_LIST = [
    "python", "hangman", "developer", "computer", "algorithm", "function",
    "variable", "keyboard", "network", "database", "package", "module",
    "iteration", "condition", "syntax", "exception", "performance"
]

HANGMAN_PICS = [
    """
     +---+
         |
         |
         |
        ===""",
    """
     +---+
     O   |
         |
         |
        ===""",
    """
     +---+
     O   |
     |   |
         |
        ===""",
    """
     +---+
     O   |
    /|   |
         |
        ===""",
    """
     +---+
     O   |
    /|\\  |
         |
        ===""",
    """
     +---+
     O   |
    /|\\  |
    /    |
        ===""",
    """
     +---+
     O   |
    /|\\  |
    / \\  |
        ==="""
]


def choose_word(word_list):
    """Return a random word from the provided list."""
    return random.choice(word_list).lower()


def display_state(secret_word, correct_guesses, wrong_guesses):
    """Return the current display string and ASCII hangman for wrong guesses."""
    displayed = " ".join([ch if ch in correct_guesses else "_" for ch in secret_word])
    hangman = HANGMAN_PICS[min(len(wrong_guesses), len(HANGMAN_PICS) - 1)]
    return hangman, displayed


def get_guess(already_guessed):
    """Prompt the player for a single-letter guess and validate input."""
    while True:
        guess = input("Guess a letter: ").strip().lower()
        if len(guess) != 1:
            print("Please enter a single letter.")
            continue
        if guess not in string.ascii_lowercase:
            print("Use letters a-z only.")
            continue
        if guess in already_guessed:
            print(f"You already guessed '{guess}'. Try a different letter.")
            continue
        return guess


def play_one_round():
    secret = choose_word(WORD_LIST)
    correct = set()
    wrong = set()
    MAX_WRONG = len(HANGMAN_PICS) - 1

    print("\nLet's play Hangman! Good luck 😄\n")
    while True:
        hangman, displayed = display_state(secret, correct, wrong)
        print(hangman)
        print("Word: ", displayed)
        print(f"Wrong guesses ({len(wrong)}/{MAX_WRONG}):", ", ".join(sorted(wrong)) or "None")
        # Check for win
        if all(ch in correct for ch in secret):
            print("\nCongratulations — you guessed the word:", secret.upper())
            return True
        # Check for loss
        if len(wrong) >= MAX_WRONG:
            print("\nNo attempts left. The word was:", secret.upper())
            return False

        guess = get_guess(correct.union(wrong))
        if guess in secret:
            correct.add(guess)
            print(f"Nice — '{guess}' is in the word!\n")
        else:
            wrong.add(guess)
            print(f"Sorry — '{guess}' is NOT in the word.\n")


def main():
    print("=== HANGMAN ===")
    while True:
        play_one_round()
        again = input("\nPlay again? (y/n): ").strip().lower()
        if again not in ("y", "yes"):
            print("Thanks for playing — see you next time!")
            break


if __name__ == "__main__":
    main()
