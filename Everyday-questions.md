# Everyday questions

Some questions don't need a language model. These are answered at once (in about a fifth of a second, plus the
time to hear you) and said aloud:

| You ask | She says |
|---|---|
| "What time is it?" | "It's quarter past three in the afternoon." |
| "What day is it?" / "What's the date?" | "It's Tuesday, November the twenty-fourth." |
| "What's playing?" / "Who's singing this?" | "This is Heart of Gold by Neil Young." (with the [DJ](Music-with-Orpheus)) |
| "When is Thanksgiving?" | "Thanksgiving is Thursday, November the twenty-sixth, in two days." |
| "How many days until Christmas?" | "Christmas is in thirty-one days, on Friday, December the twenty-fifth." |
| "Is today Halloween?" | "No, Halloween is …" |

**Holidays** are the US ones: New Year's Day, Martin Luther King Jr. Day, Valentine's Day, Presidents' Day,
St. Patrick's Day, Easter, Mother's Day, Memorial Day, Father's Day, Juneteenth, Independence Day, Labor Day,
Columbus Day, Halloween, Veterans Day, Thanksgiving, Black Friday, Christmas Eve, Christmas and New Year's Eve.

Anything else goes to the language model as usual. For other date questions ("how many days until December
5th?", "is the 30th a Monday?"), she is given the next three weeks and the coming holidays already worked out,
so she reads the answer instead of counting. Language models are bad at counting days.

The time comes from the server's time zone: set `TZ` in `.env` (INSTALL.md §3). `run-podman.sh` takes it from
the host.

These quick answers use Fortuna (from [AI Ecosystem](https://github.com/JotunheimPress/ai_ecosystem)) to tell
a question about the time from a remark about it. Without Fortuna, the holidays still answer at once; the rest
go to the model.
