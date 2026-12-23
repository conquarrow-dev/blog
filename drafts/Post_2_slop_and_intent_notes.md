# Post 2 notes: slop and intent alignment

These notes were moved out of Post 1 (`drafts/Why_Test_Kit_Was_Built.md`) when Post 1 was restructured to focus on testing. They are kept here verbatim for Post 2.

## Removed prose (was under "Another testing lib? Really…?")

When we first started using AI to write code, it was simple. Write the function name, hit `tab`, and get the function body autocompleted. For a more complicated function, writing a comment describing what it does usually did the trick. But as time passed and coding agents became more capable, people started writing whole features with one-shot prompting. The agents happily wrote thousands of lines of code, tests, and infra, and the agent loop made sure the build stayed green and the build perceived as "good". Reviews became a bureaucratic rubber stamp, since no human could keep up with the code generation speed. And for a brief moment, we were happily living in that illusion.

What a big fat lie it was.\
There are no silver bullets!\
We keep re-learning that lesson…

As you might have guessed, slop started piling up. Agents started solving the wrong problems. We humans lost track of where we were, or where we were going. But what can we do if no one wants to write or read code anymore? Other means of intent alignment were needed.\
Means such as: treat components as black boxes. Don't look inside. Assume that for a small enough, well-encapsulated component the agent will do decent work. Then try to tear it apart in tests at the seams.\
I realized I'm looking for a good way to write black-box tests, or component tests[^footnote3].

- [ ] Slop code became a real issue; needed strong guarantees on whatever we shipped
- [ ] "Slop looks right": code (and its tests) can look plausible while doing the wrong thing
- [ ] The intent gap: when nobody reads every line of every diff, how do we know intent survived into what ships?
- [ ] Classic testing pyramid (lots of unit tests, enough integration tests, a handful of e2e happy paths) no longer holds
  - [ ] Why: when AI writes both the code and the tests, it will write and test for the wrong thing
- [ ] Intent is easier to reason about in isolation, at the boundary of encapsulated components
- [ ] Conclusion / need: a way to SPEC + test properly at the component level

[^footnote3]: And intent alignment—but I'm saving that part for the next post 😉
