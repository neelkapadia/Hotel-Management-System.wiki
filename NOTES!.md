Edge cases to consider:
- Deleting a customer without checking out
- While generating invoice, give an invoice number and customer id such that both are already present. Handle this case!
- Room table view in checkin depends on the staff id of the staff who is logged in. Without staff id, this table won't be visible.

Errors to be fixed:
- When you login from front desk and go to checkin and then press home, you go to Manager's view

Assumptions:
- One room corresponds to one bookingId (E.g. If a customer books 3 rooms for more number of people, each of the rooms will have a separate bookingId and 3 bills will be generated for the same). You can only select one room during checkin. You can select many customers.
- Update invoice not present. If you want to update invoice, update service records and regenerate invoice.
- Cannot the update hotel id and room id associated with a service id. If want to update, then delete existing service record and create new.
- If a staff added / updated service record, then it is considered that the staff served the customer associated with that service record. Therefore, it will come in the report of which staff served which customers.
- For reporting occupancy, we are not showing entries with zero occupancy.
- Report between date range, start date is inclusive and end date is exclusive.
- Number of people selected for a room should be less than the room capacity.
- Check-in time is taken as the time at that instant using Calendar functionality.

To do:
- Add, update, delete Service Cost
- Report Total Occupancy query is wrong - CHECK!!
- HOME button in Update Service Record exits app
- Add service should add values in relations as well
- While adding customer, add SSN and paymentInformation

Checkin operation:
1. Add only 1 entry in `booking info`
2. Add only 1 entry in `bill info`
3. Add only 1 entry in `isAssigned`
  a. Also set availability of that room to 0. (Should not be visible next time)
4. Add only 1 entry in `has`
5. Add entries = number of customers, in `gets`
6. If presidential suite then:
  a. If catering staff and room service staff both are available only then 
    (i) make roomservice staff avail 0
    (ii) add only 1 entry in isAssignedRoomService
    (iii) make catering staff avail 0
    (iv) add only 1 entry in isAssignedCaterer
  b. If either of them not available then
    (i) rollback the transaction
  c. If both not available then
    (i) Display it to the user that staff is not available (CHECK if this is what we want to do)