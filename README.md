# 🎮 Game Glitch Investigator: The Impossible Guesser

## 🚨 The Situation

You asked an AI to build a simple "Number Guessing Game" using Streamlit.
It wrote the code, ran away, and now the game is unplayable. 

- You can't win.
- The hints lie to you.
- The secret number seems to have commitment issues.

## 🛠️ Setup

1. Install dependencies: `pip install -r requirements.txt`
2. Run the broken app: `python -m streamlit run app.py`

## 🕵️‍♂️ Your Mission

1. **Play the game.** Open the "Developer Debug Info" tab in the app to see the secret number. Try to win.
2. **Find the State Bug.** Why does the secret number change every time you click "Submit"? Ask ChatGPT: *"How do I keep a variable from resetting in Streamlit when I click a button?"*
3. **Fix the Logic.** The hints ("Higher/Lower") are wrong. Fix them.
4. **Refactor & Test.** - Move the logic into `logic_utils.py`.
   - Run `pytest` in your terminal.
   - Keep fixing until all tests pass!

## 📝 Document Your Experience

- [x] Describe the game's purpose.
  The game is a number guessing game built with Streamlit where players select a difficulty level (Easy, Normal, Hard) to set the range of possible secret numbers. Players have a limited number of attempts to guess the secret number, receiving hints ("Too High" or "Too Low") after each guess. The game tracks score based on attempts used, and includes features like a new game button and developer debug info.

- [x] Detail which bugs you found.
  - The secret number was resetting on every "Submit" click due to missing session state checks, making the game unwinnable.
  - The hints were inverted: for a guess too low, it said "Go LOWER!" instead of "Go HIGHER!", and vice versa.
  - The "New Game" button used a hardcoded range (1-100) instead of the selected difficulty's range.
  - The attempts counter started at 1, causing the "attempts left" display to be off by one.
  - Functions like check_guess, parse_guess, and update_score were not refactored into logic_utils.py as intended.

- [x] Explain what fixes you applied.
  - Added `if "secret" not in st.session_state` and `if "attempts" not in st.session_state` to persist the secret number and attempts across Streamlit reruns.
  - Corrected the check_guess logic by changing `if secret > guess` to `if guess > secret` for proper high/low detection.
  - Updated the new_game button to use `random.randint(low, high)` based on difficulty instead of hardcoded values.
  - Initialized attempts to 0 instead of 1 for accurate attempt counting.
  - Refactored parse_guess, check_guess, and update_score into logic_utils.py, and added a new pytest test to target the hint bug.
  - Added comments near each fix explaining the collaboration with AI (GitHub Copilot).

## 📸 Demo

- ![Winning Game](winning.png) [Insert a screenshot of your fixed, winning game here]

## 🚀 Stretch Features

- [ ] [If you choose to complete Challenge 4, insert a screenshot of your Enhanced Game UI here]
