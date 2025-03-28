## Work Instruction for Filtering Event Series on an NCIDS Dynamic List

The following work instruction was created for the use of the NCIDS Dynamic List on Mini Landing Pages as it introduced the ability to place Events in a Dynamic List with a new feature for filtering the events displayed on the dynamic list by the event series the events are in.

### Steps

1. Once the NCIDS Dynamic List has been added to a Mini Landing Page, the Source View has been set to "Events", and the Display has been set to "NCIDS Collection Events Past" or "NCIDS Collection Events Future", the Options field can be expanded using the dropdown arrow and the user will be able to see the sub-fields within the options shown below.

![image](https://github.com/user-attachments/assets/98422d82-5837-420d-8f04-88b07dac6d76)

2. The Event Series can be set by adding the appropriate numerical entry into the Argument field. Note: the Argument is environment specific, so the user will need to find the Event Series ID using the following steps.

3. To find the Event Series ID, scroll to the top of the current page, and and open the Structure tab on the banner in a new window.

![image](https://github.com/user-attachments/assets/04a99ac2-4db6-45ba-8256-1e62bfd538ca)

4. You will be brought to the following screen. On there, click the Taxonomy option on the Structure screen.

![image](https://github.com/user-attachments/assets/bc9bde63-3b13-4a6a-8679-b337c3b1e851)

5. This will bring you to the following screen. On there, go to the Event Series row under Vocabulary name, move over to the Operations column, and click the List terms button.

![image](https://github.com/user-attachments/assets/59396830-24a7-4938-b529-b686d3d633b6)

6. The existing Event Series will be displayed on the following page. (Note: the screenshot is from a test environment and will not directly match that of the CMS environment across the platform.) Locate the Event Series that will be used in filtering the Events Dynamic List on the original Mini Landing Page, and click on the hyperlinked Event Series Name in the Name column.

![image](https://github.com/user-attachments/assets/95ac47f5-85f1-4ec7-9817-3957562dfcd1)

7. This example uses the NCI Event Series from the test environment. On the NCI Event Series page, Find the ID number at the end of the URL. Note: Do not include the '/'. Highlight and copy the ID number from the URL.

![image](https://github.com/user-attachments/assets/5403ae18-6652-4a40-a753-1a057c27c854)

8. Return to the CMS page for the Mini Landing Page that the Events Dynamic List is being added to. Paste the Event Series ID into the Argument field of the NCIDS Dynamic List.

![image](https://github.com/user-attachments/assets/7076fe3c-f7bb-40c7-b643-7130540d6f9a)

9. Complete adding the required fields and desired optional fields, and save the page.
