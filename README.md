📝 Description
The program defines a score_words function that evaluates a collection of words using a specific rule-set: a word scores 1 point if it contains an odd number of vowels and 2 points if it contains an even number of vowels. The script defines "vowels" as 'a', 'e', 'i', 'o', 'u', and 'y'.
Technically, the script leverages the Regular Expression (regex) module to identify vowels. The function re.findall(r'[aeiouy]', word) extracts every vowel from a word into a list; the script then checks the length of this list. It uses a Generator Expression combined with the sum() function to iterate through the word list. Inside the generator, a conditional expression (ternary operator) determines the score based on the modulo result (% 2). If the vowel count is odd, the result is truthy, returning 1; otherwise, it returns 2. The main execution block handles the input by reading the count of words and the words themselves, then prints the aggregated final score. This approach is efficient and demonstrates the power of combining regex with Python's high-level sequence processing.
📄 README: Vowel Parity Word Scorer
This program calculates a cumulative score for a list of words based on the count of vowels (including 'y') found in each word.
🛠 The Algorithm
Vowel Identification: The script uses the regex pattern [aeiouy] to locate all vowels within a string.
Parity Calculation:
For each word, it counts the total number of vowels.
It applies the Modulo 2 operation to the count.
Scoring Logic:
Odd Vowels: If count % 2 != 0, the word is worth 1 point.
Even Vowels: If count % 2 == 0, the word is worth 2 points.
Aggregation: The scores for all words are summed up using a single-pass generator expression to produce the final integer result.
