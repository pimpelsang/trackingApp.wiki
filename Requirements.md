# Requirements

Build pipedrive extension. For companies who use pipeline to track after sale work process also. Creates value by providing better progress visibility for end customers and freeing your customer support time. 

### Setup
1. Accessing setup page

    1. Opening [www.tracking-page-service.com/pipedrive](http://www.tracking-page-service.com/pipedrive) and clicking "start integration" button.

    2. Extension enabled in [pipedrive app marketplace](http://pipedrive.com/app-marketplace) redirected automatically.

2. Login to pipedrive page: 

    3. Skip this step when redirected through app marketplace.

    4. Enter pipedrive user credentials (or api token?)

    5. Verify login succeeds

    6. Verify login is for admin user

3. Initial setup

    7. Create new pipeline named "work - public tracking" with stages “queued” “work started” “ready”

4. Demo gif’s

    8. Create deal with yourself (your email!) in your sales pipeline

    9. Move it to won

    10. You’ll received email with tracking url, open the page

    11. Open "work" pipeline, drag deal from “work queued” to “work in progress”

    12. Open tracking page again

    13. Move deal from "work in progress" to “completed”

    14. Check email again

### Settings page

5. Selected pipeline

    15. Shows current tracked pipeline

    16. Allow selecting another existing pipeline

    17. Explain how this pipeline will be different 

6. Select template

    18. Show template in use for email

    19. Show template in website

7. Select notifications checkboxes

    20. Automatic create work pipeline deal when sales deal "won"?

    21. Automatic email when work deal created?

    22. Automatic email when work deal marked as completed/won?

### Tracking website

8. Opening unique url page shows page containing:

    23. Tracked deal’s title

    24. Deal current status in business flow

    25. Sales person (deal owner) contact email, phone

    26. Customer info (deal person or organization)

    27. Deal states history

    28. Upcoming states (as future, defined as pipeline columns)

    29. Tracking code

    30. Company name

9. Form to add email notifications 

10. Form to add sms notification

### Background business logic

11. When deal marked as won in other pipelines create work deal

12. Add pinned note to work deal with deal public url

13. When deal created in "work" tracked page pipeline send email to customer with tracking code (if “auto-send-email” set)

14. Work deal status changes to won or moved to complete stage - send email/sms notifications
