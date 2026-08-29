System Description

The system consists of a user message that is first processed by a harness containing the language model and system prompt. The system prompt guides the model in understanding and routing each user request. From the harness, requests are directed into one of three routes based on the type of request. The bug-report route sends the request through an API Gateway to an AWS Lambda function, which processes the report and stores the resulting information in an Amazon DynamoDB table. The other two routes - FAQs and Human agent -  handle their respective request types without using the bug-report storage workflow.




┌─────────────────┐
│   User Message  │
└────────┬────────┘
         │
         ▼
┌──────────────────────────────────┐
│             Harness              │
│                                  │
│  ┌────────────┐  ┌─────────────┐ │
│  │    Model   │  │ System      │ │
│  │            │  │ Prompt      │ │
│  └────────────┘  └─────────────┘ │
└────────┬─────────────────────────┘
         │
         ▼
   ┌─────────────────┐
   │ Request Routing │
   └────────┬────────┘
            │
     ┌──────┼───────────────┐
     │      │               │
     ▼      ▼               ▼
┌────────┐ ┌────────────┐ ┌──────────────┐
│ Human  │ │   FAQ      │ │ Bug-Report   │
│        │ │            │ │    Route     │
└────────┘ └────────────┘ └──────┬───────┘
                                 │
                                 ▼
                         ┌────────────────┐
                         │    Gateway     │
                         └───────┬────────┘
                                 │
                                 ▼
                         ┌────────────────┐
                         │     Lambda     │
                         └───────┬────────┘
                                 │
                                 ▼
                         ┌────────────────┐
                         │    DynamoDB    │
                         └────────────────┘
