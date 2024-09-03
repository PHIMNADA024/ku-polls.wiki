# KU Polls Domain Model

## Iteration 1 Domain Model

![6510545641_KU_Polls_UML_domain_class_diagram drawio](https://github.com/user-attachments/assets/9a950d54-8dc9-4332-b245-8b34dc47f58e)

### Iteration 1 Domain Model Description
* **Question:** A poll question with a text description and a publication date.
* **Choice:**  An option for a poll question, linked to a specific question with a text description and vote count.

## Iteration 2 Domain Model 
![KU_Polls_UML_domain_class_diagram drawio](https://github.com/user-attachments/assets/e51b054a-271f-476c-b59a-85c8f666b230)

### Iteration 2 Domain Model Description
* **Question:** A poll question with a text description and a publication date.
* **Choice:**  An option for a poll question, linked to a specific question with a text description and vote count.
* **User:** Represents users who can vote in polls. Includes authentication information.
* **Vote:** Records a user’s vote for a specific choice in a poll. Links a user to a choice.

## Domain Model: Counting Votes for a Choice

Counting Votes for a Choice
Use the following efficient Django ORM method to count votes for a choice:

```
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return Vote.objects.filter(choice=choice).count()
```
This approach directly queries the database, making it much faster and more efficient than iterating over all vote objects in Python. Avoid inefficient methods that load all votes into memory.