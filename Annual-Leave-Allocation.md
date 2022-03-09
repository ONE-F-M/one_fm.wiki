At first, go through core features of [Leave Allocation](https://docs.erpnext.com/docs/user/manual/en/human-resources/leave-allocation) in ERPNext.

Incrementing the Annual Leave Allocation (Leave Type - checked [Is Paid Annual Leave](https://github.com/ONE-F-M/One-FM/wiki/Annual-Leave)) based on the Attendance and Sick Leave (Leave Type - checked [Is Paid Sick Leave](https://github.com/ONE-F-M/One-FM/wiki/Sick-Leave)) taken.

Increase daily leave balance for Annual Leave Allocation. It is the Leave Allocation for every employee with a leave type marked true for `Is Paid Annual Leave`. 
* Get List of Leave Allocation for today of a Leave Type (having Is Paid Annual Leave marked True)
  * Iterate Allocation List to increment Allocation.
  * Check whether the employee is allowed to avail incrementing the leave allocation.
     * Check if employee absent today then not allow annual leave allocation for today.
     * If Leave Application exists for the day, check the Leave Allocation Matrix stored inside the Leave Type to allow allocation.
     * Check if Leave Type in the Matrix and Leave Application (Leave Type) are the same and if Approval Status in Matrix and Leave Application Status are also same, then set allow_allocation as True.
  * Get Number of Leave Allocated for the allocation of the employee and add the factor of leave allocation (annual_leave_balance/365)
  * Update Leave Ledger to reflect the Leave Allocation
