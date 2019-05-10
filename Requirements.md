The Apogaea Volunteer Check-In app will be an Android app to allow administrators and department leads to check users into their shifts and track performance without an internet connection. Information about the event should be cached when the user first logs in (at home), so when they use the app at the event they don't need an internet connection. Since 2016, Apogaea has been held in a desert valley on the southern border of Colorado. In this remote location, regular cell service is spotty at best and data service is essentially non-existent. Once the user returns to civilization, the app should automatically update the server.

## Requirements
When a user logs into the app, their account permission needs to be checked to make sure they are an admin or a department lead.
- If they are a regular user an error message should appear.
- If they are authorized, the app should automatically make API calls to the server to fetch all of the information about the event and cache it locally on the device.
    - Event name and description
    - All departments
    - All roles within each department
    - Entire schedule for each role within each department
    - User data for each shift on the schedule

The dashboard should also check if an event is currently ongoing.
- If an event is ongoing or upcoming, display the event name, dates, and description of the event with a button to check users in
- If there is no ongiong or upcoming event, display an error message

When an admin starts the user check-in process, they should first be shown a list of all available departments.

After selecting a department, a schedule should be displayed of all the shifts that day. Each shift would display the role (♪), time, the name of the volunteer, and a button to indicate the status of the volunteer.
- The status of the volunteer would first say "Showed up?" with two greyed out buttons "Yes" and "No"
- After clicking the "No" button, the button should turn red to signify that it has been selected.
- After clicking the "Yes" button, the status would change to "Did a good job?" with two new greyed out "Yes" and "No" buttons
- The no button would behave in the same way as the showed up button, turning red
- The yes button should turn green when clicked
- The buttons could be as simple as checkmark and X symbols

(♪) For example, in a restaurant the roles could be "chef", "line cook", and "server"

There should also be a menu to change the date being displayed.
- Defaults to displaying shifts from the current day
- If the event is upcoming, it should default to the first day of the event

If an individual shift is clicked on, there should be a more detailed view showing the shift description and the user's full profile information. This menu should also display the "Showed up" and "Did a good job" options separately, unlike the main schedule page. This will allow admins to go back and correct mistakes when necessary.
- Burner Name
- Real Name
- Email

## Pages (Need wireframes)
- [ ] Login
- [ ] Account
    - [ ] Admin
        - [ ] When event is ongoing
        - [ ] When no event is occurring (error)
    - [ ] Regular user (error)
- [ ] Departments
- [ ] Schedule
- [ ] Individual Shift

## Development roadmap
- May 10th - Basic prototype to log in with a session cookie
- May 17th - All pages created, basic server-side API created
- May 24th - All features finished, then spend a week testing and doing bugfixes
- May 31st - Testing on site at work weekend, have other volunteers start using the app, more bug fixes if necessary
- June 6th - Apogaea officially starts
