# text-and-number-tools
A simple single-file Python script that reports word count, longest word, reversed sentence, and prime number check.
import math
import string


def count_words(sentence: str) -> int:
    """Return the number of words in the given sentence."""
    return len(sentence.split())


def find_longest_word(sentence: str) -> str:
    """Return the longest word in the sentence, ignoring punctuation."""
    translator = str.maketrans("", "", string.punctuation)
    cleaned_words = [word.translate(translator) for word in sentence.split()]
    cleaned_words = [word for word in cleaned_words if word]

    if not cleaned_words:
        return ""
    return max(cleaned_words, key=len)


def reverse_sentence(sentence: str) -> str:
    """Return the reversed version of the given sentence."""
    return sentence[::-1]


def is_prime(number: int) -> bool:
    """Return True if the given integer is prime, otherwise False."""
    if number < 2:
        return False
    if number == 2:
        return True
    if number % 2 == 0:
        return False

    limit = math.isqrt(number)
    for divisor in range(3, limit + 1, 2):
        if number % divisor == 0:
            return False
    return True


def main() -> None:
    print("=== Text and Number Tools ===\n")

    # Text section
    sentence = input("Enter a sentence: ").strip()
    word_count = count_words(sentence)
    longest_word = find_longest_word(sentence)
    reversed_text = reverse_sentence(sentence)

    print("\n--- Text Results ---")
    print(f"Word count:   {word_count}")
    print(f"Longest word: {longest_word if longest_word else 'N/A'}")
    print(f"Reversed:     {reversed_text}")

    # Number section
    print("\n--- Number Tool ---")
    raw_number = input("Enter a whole number to check if it is prime: ").strip()
    try:
        num = int(raw_number)
        prime_status = "Yes, it is prime." if is_prime(num) else "No, it is not prime."
        print(f"Number:       {num}")
        print(f"Prime check:  {prime_status}")
    except ValueError:
        print(f"Invalid input: '{raw_number}' is not a valid whole number.")


if __name__ == "__main__":
    main()