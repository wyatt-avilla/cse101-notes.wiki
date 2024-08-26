# Good Practice


# What's the big deal?
Code isn't always about being compact and efficient, it's also about being maintainable. Sure, getting the best performance is preferable, but if we're talking negligible gains, for a complete destruction of readability, then all you've done is made unrefactorable code. We're all students and, in the grand scheme of things, beginners. So we will make a lot of mistakes, we will write awful code, and that is to be expected. So, preferably you write code that is understandable and open to refactoring.

Why should I care if I'm the only person looking at my code? Great question, it depends. If you for-see this being a short project, that you write once and will never need to touch again, well, as long as nothing goes wrong with it, you're fine. But preferably, you are kind to your future self, who will most likely not remember the reasoning behind each line or why you wrote it that way. If you're working on a longer term project, well then readable and maintainable code is much more important, because as the needs of your project change, you will need to change existing code to accommodate that, and you'd really prefer to be able to read it. And most importantly __be kind__ to the people you __work with__.

Writing unmaintainable code is fine if you're writing scripts for yourself, but if you are writing code at your job, the last thing you want is to be chewed out by a college for wasting their afternoon.

# Style Tips
While style is subjective, generally speaking, you want a consistent style. Below are some tips from _The Elements of Programming Style, Second Edition_, Brian W. Kernighan and P. J. Plauger, Bell Telephone Labs, 1978. That stand the test of time. These are generally applicable to any situation you might come across in your coding adventures. For the sake of clarity, any indents are tidbits/notes added by wiki editors.

## Be Concise
- Write Clearly - Don't be too clever.
- Say what you mean, simply and directly.
- Avoid temporary variables.
- Write clearly - don't sacrifice clarity for "efficiency."
- Let the machine do the dirty work.
- Replace repetitive expressions by calls to a common function.
- Parenthesize to avoid ambiguity.
- Choose variable names that won't be confused.
- Avoid unnecessary branches.
- Use the "telephone test" for readability.
  - If you were to read your code (or an explanation) aloud over the phone to someone, that person should be able to understand it without needing clarifications.
- Make your programs read from top to bottom.
  - This is the way most people read, after all.
- Use arrays to avoid repetitive control sequences.
  - Not literal: instead of using if-else/switch blocks, use data structures designed for the job where applicable.

## Code Quality
- Make it right before you make it faster.
- Keep it right when you make it faster.
- Make it clear before you make it faster.
- Don't stop with your first draft.
- Use library functions.
  - Unless there is sufficient reason to use your own implementation, use the work of others, it's generally more robust then you'll have the time to implement.
- Use the good features of a language; avoid the bad ones.
  - Some languages are meant for specific things, leverage the strengths of a language, and know when another may be a better fit for a particular problem.
  - Feature bloat is real!
- Don't sacrifice clarity for small gains in "efficiency."
- Keep it simple to make it faster.
- Don't diddle code to make it faster - find a better algorithm.
  - The last 3 tips all centre on the idea that, ultimately, the big picture is what matters. You aren't going to beat the performance of Quicksort by fine-tuning bit operations on Bubble-sort.
- Modularize. Use subroutines.
- Each module should do one thing well.
- Make sure every module hides something.
  - C++ Tip: Inline functions are great for one off chunks of code that clutter a function.
- Don't patch bad code - rewrite it.
- Write and test a big program in small pieces.
  - That is, find the smallest fail case.
- Make sure comments and code agree.
- Don't comment bad code---rewrite it.
  - This touches on the idea of "Self Commenting Code", the idea that your code should be self-explanatory whenever possible. Reserve comments to explain the abstract for blocks of code that are unlikely to change (Ideally, you never need to change a comment.)
- Use variable names that mean something.
- Indent to show the logical structure of a program.

## Program Defensively
- Test input for validity and plausibility.
- Make sure input cannot violate the limits of the program.
- Identify bad input; recover if possible.
- Make input easy to prepare and output self-explanatory.
- Localize input and output in subroutines.
- Make sure all variables are initialized before use.
- During debugging... Don't stop at one bug.
- Watch out for off-by-one errors.
- Avoid multiple exits from loops.
- Test programs at their boundary values.
- 10.0 times 0.1 is hardly ever 1.0.
- Don't compare floating point numbers just for equality.
  - This is less important today (in some languages you have no choice), but better safe than sorry.

These tips touch on the practice of "Defensive Programming". It's simple but pretty powerful. Instead of waiting for bugs to come to you, be proactive and think about potential fail states before you encounter them. The goal being to make your code more resistant to errors.

Defensive Programming encourages input validation, comprehensive error handling, avoiding assumptions (not every programmer will read your documentation), use of assertions, avoid crashing by disabling features, add fail-safes and lastly, write good documentation.

Bonus Tip from Brian W. Kernighan
- Debugging is twice as hard as writing the code in the first place. Therefore, if you write the code as cleverly as possible, you are, by definition, not smart enough to debug it.
