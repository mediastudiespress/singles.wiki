# Feature Specs

## Assumptions

* specs live in Issues 
* all-in-one, with [collapsible sections](https://gist.github.com/pierrejoubert73/902cc94d79424356a8d20be2b382e1ab) for dense/lengthy bits (e.g., emails)
* oriented around user interaction

## Three sections

### 1. What & why

* a brief description of feature
* rationale/purpose for feature 

### 2. How

* step-by-step detailing of feature logic/action flow, organized into labeled hierarchy (if warranted)

<details>
  <summary>Example</summary>

## 1. When "Send" is pressed

-   The system sends out [invitation
    emails](https://notes.knowledgefutures.org/pub/q6rsvdq1#a.-invitation-email "null")
    immediately to all new evaluators who have been selected by the EM

-   The system schedules one [reminder
    email](https://notes.knowledgefutures.org/pub/q6rsvdq1#b.-reminder-email "null"),
    if there is no reply, 5 days after the initial invitation.

## 2. When an invited evaluator presses "Request More Information" in the invitation email

-   The "Request More Information" link opens a [More
    Information](https://notes.knowledgefutures.org/pub/w2c08fjk#more-information-page "null")
    page, with a description of The Unjournal, its process, FAQs, as
    well as information about the paper-to-be-evaluated (e.g.,
    abstract).

    -   The evaluator can press "Accept," "Contact Evaluation Manager,"
        or "Decline" buttons on the
        [page](https://notes.knowledgefutures.org/pub/w2c08fjk#more-information-page "null")

### *2A. When an invited evaluator presses "Contact Evaluation Manager" on the *[*"More Information"*](https://notes.knowledgefutures.org/pub/w2c08fjk#more-information-page "null")* page*

-   Temporary text is displayed to indicate that the Evaluation Manager
    has been contacted and will follow up

-   The system
    [notifies](https://notes.knowledgefutures.org/pub/q6rsvdq1#a.-emom-notification-request-for-more-information "null")
    the EM/OMs by email indicating that the invited evaluator has
    requested contact with the EM

-   The system adds a status indicator to the email-queue UI (user
    interface) to indicate the more-information request

### *2B. When an invited evaluator presses "Accept" on the *[*More Information*]( "null")* page* {#2b-when-an-invited-evaluator-presses-accept-on-the-more-information-page}

-   See below ('3A. *When an evaluator presses "Confirm Accept" on the
    Confirm Accept page'*)

### *2c. When an invited evaluator presses "Decline" on the *[*More Information*]( "null")* page* {#2c-when-an-invited-evaluator-presses-decline-on-the-more-information-page}

-   See below ('*4. When an invited evaluator presses "Decline" in the
    invitation email')*

## 3. When an invited evaluator presses "Accept" in the invitation email

-   The Accept link opens a [Confirm
    Accept](https://notes.knowledgefutures.org/pub/w2c08fjk#confirm-accept-page "null")
    page, with a pre-filled deadline in a form field (set with a
    three-week default), with the option for the evaluator to suggest a
    different deadline.

    -   The
        [page](https://notes.knowledgefutures.org/pub/w2c08fjk#confirm-accept-page "null")
        includes a short description of Unjournal, etc., with links to
        more information, as well as information about the
        paper-to-be-evaluated

    -   The evaluator can press "Confirm Accept," "Contact Evaluation
        Manager," or "Decline" buttons

### *3A. When an evaluator presses "Confirm Accept" on the *[*Confirm Accept*](https://notes.knowledgefutures.org/pub/w2c08fjk#confirm-accept-page "null") *page* {#when-an-evaluator-presses-confirm-accept-on-the-confirm-accept-page}

-   The system unschedules any remaining invitation-reminder emails for
    that evaluator, along with the EM/OM non-reply notification email.

-   The system sends an
    [email](https://notes.knowledgefutures.org/pub/q6rsvdq1#c.-evaluator-accepts-email "null")
    to the evaluator with brief instructions, the deadline, information
    about the paper-to-be-evaluated, and a prominent link to the
    Evaluation Form

-   The system sends an
    [email](https://notes.knowledgefutures.org/pub/q6rsvdq1#b.-emom-notification-evaluator-accepts "null")
    notifying the EM/OM of the acceptance, which includes the deadline
    (default or evaluator-specified)

-   The system adds a status indicator to the email-queue UI to indicate
    acceptance

-   The system schedules three [reminder-to-submit-evaluation
    emails](https://notes.knowledgefutures.org/pub/q6rsvdq1#d.-accepted-evaluator-reminder-emails "null")
    to the evaluator, pegged to the deadline: (1) one week before
    deadline; (2) day of deadline; and (3) one week after deadline

-   The system schedules an email notifying the EM/OM of non-submission
    on the third date, i.e., one week after deadline

### *3B. When an invited evaluator presses "Contact Evaluation Manager" on the *[*Confirm Accept*](https://notes.knowledgefutures.org/pub/w2c08fjk#confirm-accept-page "null")* page* {#when-an-invited-evaluator-presses-request-more-information-on-the-confirm-accept-page}

-   Temporary text is displayed to indicate that the Evaluation Manager
    has been contacted and will follow up

-   The system
    [notifies](https://notes.knowledgefutures.org/pub/q6rsvdq1#a.-emom-notification-request-for-more-information "null")
    the EM/OMs by email, indicating that the invited evaluator has
    requested contact with the EM

-   *Future implementation*

    -   The system adds a status indicator to the email-queue UI (user
        interface) to indicate the more-information request

    -   An email form (or new page with email form) appears

    -   Email is sent to EM/OMs, with invited evaluator cc'd

    -   *Note: replaces existing EM/OM email notification *

## 4. When an invited evaluator presses "Decline" in the invitation email, the [More Information](https://notes.knowledgefutures.org/pub/w2c08fjk#more-information-page "null") page, or the [Confirm Accept](https://notes.knowledgefutures.org/pub/w2c08fjk#confirm-accept-page "null") page {#when-an-invited-evaluator-presses-decline-in-the-invitation-email}

-   The Decline link opens a
    [Decline](https://notes.knowledgefutures.org/pub/w2c08fjk#decline-page "null")
    page which confirms the decline

-   The system unschedules remaining reminder emails for the invited
    evaluator

-   The system
    [notifies](https://notes.knowledgefutures.org/pub/q6rsvdq1#d.-emom-notification-invited-evaluator-declines "null")
    the EM/OM*s* by email to indicate the decline

-   The system adds a status indicator to the email-queue UI to indicate
    the decline

-   *Note: An invited evaluator can change their mind and Accept or
    Request More Information later*

-   *Future implementation*

    -   The Decline page includes optional Feedback and Suggested
        Evaluators fields and language (text
        [here](https://notes.knowledgefutures.org/pub/w2c08fjk#nr5cnq4j9wx "null")
        )

## 5. When an evaluator submits an evaluation

-   The system unschedules (1) any remaining
    reminder-to-submit-evaluation emails to the evaluator, and (2) also
    unschedules the email notifying the EM/OMs of non-submission

-   The system sends an
    [email](https://notes.knowledgefutures.org/pub/q6rsvdq1#e.-submitted-evaluation-email-to-evaluator "null")
    to the evaluator, confirming submission and thanking the evaluator

-   The system
    [notifies](https://notes.knowledgefutures.org/pub/q6rsvdq1#e.-emom-notification-evaluation-submitted "null")
    the EM/OMs by email that the evaluation has been submitted

-   The system adds a status indicator to the email-queue UI to indicate
    submission

-   The system updates the Stages view for the evaluated Pub, to add or
    update "Contents: Evaluation (x)" and a link to the evaluation
    anchored by "Evaluation x of 'paper-to-be-evaluated-title'"

## 6. When an invited evaluator does not reply within a specified window {#if-an-invited-evaluator-does-not-reply-within-a-specified-window}

-   The system adds a status indicator to the email-queue UI to indicate
    non-reply

-   The system
    [notifies](https://notes.knowledgefutures.org/pub/q6rsvdq1#c.-emom-notification-invited-evaluator-has-not-responded "null")
    the EM/OMs by email that the invited evaluator has not replied
    within the window (10 days after original invitation)

## 7. When a confirmed evaluator has not submitted their evaluation one week after the deadline

-   The system adds a status indicator to the email-queue UI to indicate
    overdue evaluation

-   The system
    [notifies](https://notes.knowledgefutures.org/pub/q6rsvdq1#f.-emom-notification-accepted-evaluation-has-not-been-submitted-one-week-after-the-deadline "null")
    the EM/OMs by email that the confirmed evaluator has not been
    submitted the accepted evaluation one week after the deadline

</details>


### 3. Notes

* additional context/supporting docs/links to Issues
* future improvements