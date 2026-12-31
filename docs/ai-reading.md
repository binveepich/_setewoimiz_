# Reading Tarot with AI

Give the model the question, the ordered draws and the matching records from the [sample data](../knowledge/tarot/sample.json). The example uses upright cards.

```json
{
  "question": "I keep putting off a personal project. Where should I start?",
  "spread_id": "notice-release-try",
  "draws": [
    {
      "position_id": "notice",
      "card_id": "the-moon"
    },
    {
      "position_id": "release",
      "card_id": "eight-of-swords"
    },
    {
      "position_id": "try",
      "card_id": "page-of-pentacles"
    }
  ]
}
```

Match each ID to its record. If a record is missing, ask for it before interpreting that draw.

## Suggested prompt

> Reply in English unless the reader requests another language. Start with the question. Acknowledge feelings the reader has named and ask before assuming others.
>
> For each card, name its position and use one supplied image to explain your interpretation. Distinguish what the image shows, what you infer and what the reader has shared. Include the position and card IDs so the reader can check your work.
>
> Connect the cards into one reading. Leave room for uncertainty about future events and other people’s thoughts. Close with one question and a small optional step.

[See the worked example](../knowledge/tarot/reading-example.md).
