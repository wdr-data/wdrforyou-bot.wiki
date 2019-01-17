# Event-Tracking

In order to gain insights about performance and user interaction, we use event tracking.

Before any event is tracked, we confirm within our code that the user agreed in doing so by 
`if (chat.trackingEnabled)`.

The following events are tracked in the following form `( category, action, label )`

`('DefaultReply', 'QuestionForContact', chat.language)`

`('DefaultReply', defaultSpeakToNo, chat.language)`

`('DefaultReply', defaultSpeakToYes, chat.language)`


`('Analytics', 'Allowed', chat.language)`

`('Analytics', 'Denied', chat.language)`

`('Analytics', 'Read Data Policy', chat.language)`


`('Report', 'Full report', report.headline)`

`('Report', 'Media', report.headline)`



`('Interaction', 'Like-Button', chat.language)`

`('Interaction', 'CompanyDetailsFull', chat.language)`

`('Interaction', 'AboutServiceFull', chat.language)`

`('Interaction', 'Conversation', chat.language)`

`('Interaction', 'Sharing', chat.language)`



`('Subscription', 'Show options', chat.language)`

`('Subscription', 'Subscribe', chat.language)`

`('Subscription', 'Unsubscribe', chat.language)`

!!! Note, that `Subscription` contains only changes of subscriptions, since we ask only afterwards for consent.

In order to obtain the correct subscriptions numbers, we will count database entries.
