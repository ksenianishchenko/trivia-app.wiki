# Overview 
The Workflow is a separate module whose function is to control a wizard flow. The workflow definition is similar to Amazon State Language for AWS Step Functions and describes the entire flow and branching.

## Workflow Definition
There is a similar workflow definition described by AWS - Step Functions. To fully understand the idea - read here for more details https://docs.aws.amazon.com/step-functions/latest/dg/concepts-amazon-states-language.html.
```
GET /api/v1/trivia/{trivia_id}
200 OK application/json
{
  "startAt": "0",
  "steps": {
    "0": {
      "type": "TriviaQuestion",
      "id": "0",
      "next": "1",
      "end": false
    },
    "1": {
      "type": "TriviaQuestion",
      "end": false,
      "next": "display-results-step"
    },
    "display-results-step": {
      "type": "TriviaResult",
      "end": true
    }
  }
}
```

**startAt** - indicates the first step of the workflow

**steps**: describes all steps and how they interact with each other

# Workflow Router
In the example above, the workflow definition provides a list of all steps within a trivia and describes the navigation behavior between steps. Now, we must understand how to read it and use it in our application