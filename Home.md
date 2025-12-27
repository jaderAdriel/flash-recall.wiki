```mermaid
classDiagram

	User --> Deck
        User --o Card
	Deck --o Card
	Card --* Review
	
    class User {
    	+String email
    	-String password
    	+String name
    }

    class Deck {
    	+int id
    	+String name
    	+String description
    }

    class Card {
    	+int id
    	+String question
    	+String correct_answer
        +bool active
        +datetime next_review
    }

   class Review {
		+String answer
		+datetime created_at
		+boolean is_correct
	}

```
