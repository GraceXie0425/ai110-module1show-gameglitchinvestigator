# 💭 Reflection: Game Glitch Investigator

Answer each question in 3 to 5 sentences. Be specific and honest about what actually happened while you worked. This is about your process, not trying to sound perfect.

## 1. What was broken when you started?

- What did the game look like the first time you ran it?
Answer: range always same, after submit guess the hint always show "go lower"
- List at least two concrete bugs you noticed at the start  
  (for example: "the hints were backwards").
  Answer:
  - hint always "go lower"
  - range from setting are different with actual game page range
  - the correct number out of range
  - new game button didn't work
  - attempts number should start with same as setting attempts allowed


---

## 2. How did you use AI as a teammate?

- Which AI tools did you use on this project (for example: ChatGPT, Gemini, Copilot)?
  Answer: I used GitHub Copilot as the primary AI tool for code suggestions, debugging, and refactoring.

- Give one example of an AI suggestion that was correct (including what the AI suggested and how you verified the result).
  Answer: Copilot suggested correcting the inverted logic in the check_guess function by changing the condition from "if secret > guess" to "if guess > secret" to properly determine if the guess is too high or too low. This was correct because the original logic was causing hints to lie (e.g., saying "Go LOWER!" for a too-low guess). I verified it by running the pytest tests, which passed, and by playing the game to confirm the hints now accurately guided the player toward the correct number.

- Give one example of an AI suggestion that was incorrect or misleading (including what the AI suggested and how you verified the result).
  Answer: Copilot initially suggested initializing the attempts counter to 1 instead of 0, implying that the first attempt should count as used from the start. This was misleading because it caused the "attempts left" display to show one fewer attempt than available at the beginning of the game. I verified this by running the app and observing that the attempts left started at 7 instead of 8 for Normal difficulty, and corrected it by setting attempts to 0, which fixed the display.

---

## 3. Debugging and testing your fixes

- How did you decide whether a bug was really fixed?
  Answer: I decided a bug was really fixed by running automated tests (pytest) to check the logic and manually testing the game in the browser to ensure user-facing behavior was correct, such as hints being accurate and the secret not resetting unexpectedly.

- Describe at least one test you ran (manual or using pytest) and what it showed you about your code.
  Answer: I ran pytest on tests/test_game_logic.py, which executed unit tests for the check_guess function. It showed that all 4 tests passed, confirming that the function correctly identified winning guesses, too-high guesses, and too-low guesses with the right outcomes and messages.

- Did AI help you design or understand any tests? How?
  Answer: Yes, Copilot helped me design a new test case (test_hint_for_too_low_guess) to specifically verify the fix for the inverted hint bug. It suggested testing a scenario where the guess is lower than the secret to ensure the outcome is "Too Low" and the message is "Go HIGHER!", which helped validate the repair and prevent future issues.

---

## 4. What did you learn about Streamlit and state?

- How would you explain Streamlit "reruns" and session state to a friend who has never used Streamlit?
  Answer: Streamlit "reruns" are like refreshing the entire app every time you interact with it—like clicking a button or changing a slider—the script runs from top to bottom again, which is why variables reset unless you save them. Session state is Streamlit's way of remembering data between these reruns, like storing the secret number or attempt count in a special dictionary so it persists across interactions, preventing things from resetting unexpectedly.

---

## 5. Looking ahead: your developer habits

- What is one habit or strategy from this project that you want to reuse in future labs or projects?
  - This could be a testing habit, a prompting strategy, or a way you used Git.
  Answer: I want to reuse the habit of writing and running unit tests with pytest after every fix to ensure code changes don't break existing functionality, as it helped catch and validate the hint logic repair.

- What is one thing you would do differently next time you work with AI on a coding task?
  Answer: Next time, I would test AI-generated code more thoroughly before assuming it's correct, rather than diving into debugging later, to catch issues like the inverted logic earlier.

- In one or two sentences, describe how this project changed the way you think about AI generated code.
  Answer: This project showed me that AI-generated code can have subtle bugs despite looking correct, so I now approach it with more skepticism and prioritize testing. It also highlighted AI's value as a collaborative tool for quick fixes and suggestions, but human verification is essential for reliability.
