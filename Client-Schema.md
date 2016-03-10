# Table: `allowed_cards`

| Column Name | Description | Column Type |
| ----------- | ----------- | ----------- |
| user_id     | The unique ID from the Door-Server database | Primary Key, Integer |
| card_key    | The hexadecimal string for the key stored on the card (0-9a-f) | Unique, Varchar, 64 length, not nullable |