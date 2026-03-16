Use case 1: Commitment increase

Current allocation is $100 and it got increased by 20% to $120

1.1 Fully allocated

Initial allocation is

Portfolio A - 50

Portfolio B - 50

After commitment change system will automatically increase the allocation with an option with the user to change it

Portfolio A - 50

Portfolio B – 50

If a user plans to change the portfolio allocation further validation should be in place if input value is less than the funded commitment for that portfolio

1.2 Partially allocated

Initial allocation is

Portfolio A - 70

System will not do any changes automatically and will allow user to change it. If a user plans to change the portfolio allocation further validation should be in place if input value is less than the funded commitment for that portfolio

Use case 2: Commitment decrease

Current commitment is $100 and it got decreased by 20% to $80

Fully or partially allocated, system will not do any changes automatically and will allow user to change it. If a user plans to change the portfolio allocation further validation should be in place if input value is less than the funded commitment for that portfolio


Confluence

https://cwan.atlassian.net/browse/GAL-4496 

Testing edit allocation and edit commitment on edit facility form.

Handlings

We are giving user support for editing Facility Commitment amount (in General section) and allocation amount (in Allocation section) in edit facility form.

Fully allocated facility Scenarios.

Test Case 1: Edit facility commitment amount for unfunded facility by increasing the facility commitment (upscaling) .

Description: We will increase the facility commitment amount .

Expected Behavior:

The distribution% for each allocated portfolios remains as it is but the allocated amount increases for these allocated portfolios based on formula ( Percentage allocated to portfolio * Facility Commitment) / 100.

Example: We have prefilled Facility commitment as 10,000 and they have 3 portfolios 

Prefilled Portfolio values

P1 → 10% → 1,000

P2 → 20% → 2,000

P3 → 70% → 7,000

Now we increase Facility commitment to 1,00,000.

New Portfolio values

P1 → 10% → 10,000

P2 → 20% → 20,000

P3 → 70% → 70,000

Prefilled screenshots

Screenshots after editing facility commitment

Test Case 2: Edit facility commitment amount for unfunded facility by decreasing the facility commitment (downscaling) .

Description: We will decrease the facility commitment amount .

Expected Behavior:

The distribution% for each allocated portfolios remains as it is but the allocated amount decreases for these allocated portfolios based on formula ( Percentage allocated to portfolio * Facility Commitment) / 100.

Example: We have prefilled Facility commitment as 1,00,000 and they have 3 portfolios 

Prefilled Portfolio values

P1 → 10% → 10,000

P2 → 20% → 20,000

P3 → 70% → 70,000

Now we increase Facility commitment to 10,000.

New Portfolio values

P1 → 10% → 1,000

P2 → 20% → 2,000

P3 → 70% → 7,000

Prefilled screenshots

Screenshots after editing facility commitment



Test Case 3: For unfunded facility edit allocation amount for individual portfolio allocations then increase the facility commitment amount(upscaling).

Description: We will change the portfolio allocation amount then increase the commitment amount

Expected Behavior:

The distribution % for each allocated portfolio recalculates on the fly when their allocation amount changes based on formula ( Amount allocated to portfolio / Facility Commitment) * 100 and add allocation button is shown if there is some remaining commitment.

When commitment amount increases the distribution% for each allocated portfolios remains whatever was calculated in previous step but the allocated amount increases for these allocated portfolios based on formula ( Percentage allocated to portfolio * Facility Commitment) / 100.

Example: We have prefilled Facility commitment as 10,000 and they have 3 portfolios 

Prefilled Portfolio values

P1 → 10% → 1,000

P2 → 20% → 2,000

P3 → 70% → 7,000

Now we change allocation amount for each portfolio.

New Portfolio values

P1 → 20% → 2,000

P2 → 10% → 1,000

P3 → 60% → 6,000

Now we increase the the facility commitment amount to 1,00,000

New Portfolio values

P1 → 20% → 20,000

P2 → 10% → 10,000

P3 → 60% → 60,000

Prefilled screenshots

Changed allocation amount 

Screenshots after editing facility commitment

Test Case 4: For unfunded facility edit allocation amount for individual portfolio allocations then decrease the facility commitment amount(downscaling).

Description: We will change the portfolio allocation amount then decrease the commitment amount

Expected Behavior:

The distribution % for each allocated portfolio recalculates on the fly when their allocation amount changes based on formula ( Amount allocated to portfolio / Facility Commitment) * 100 and add allocation button is shown if there is some remaining commitment.

When commitment amount decreases the distribution% for each allocated portfolios remains whatever was calculated in previous step but the allocated amount decreases for these allocated portfolios based on formula ( Percentage allocated to portfolio * Facility Commitment) / 100.

Example: We have prefilled Facility commitment as 1,00,000 and they have 3 portfolios 

Prefilled Portfolio values

P1 → 10% → 10,000

P2 → 20% → 20,000

P3 → 70% → 70,000

Now we change allocation amount for each portfolio.

New Portfolio values

P1 → 20% → 20,000

P2 → 10% → 10,000

P3 → 60% → 60,000

Now we increase the the facility commitment amount to 10,000

New Portfolio values

P1 → 20% → 2,000

P2 → 10% → 1,000

P3 → 60% → 6,000

Prefilled screenshots

Changed allocation amount 

Screenshots after editing facility commitment

Test Case 5: For unfunded facility edit allocation amount for individual portfolio allocations and delete two of the allocation portfolio then re add one of the deleted portfolios  then decrease the facility commitment amount(downscaling).

Description: We will change the portfolio allocation amount then delete two portfolios then re-add one of the deleted portfolio with updated amount then decrease the commitment amount

Expected Behavior:

The distribution % for each allocated portfolio recalculates on the fly when their allocation amount changes based on formula ( Amount allocated to portfolio / Facility Commitment) * 100 and add allocation button is shown if there is some remaining commitment and deleted portfolios are removed.

On clicking add allocation we can re-add one of the deleted portfolios.

When commitment amount decreases the distribution% for each allocated portfolios remains whatever was calculated in previous steps but the allocated amount decreases for these allocated portfolios based on formula ( Percentage allocated to portfolio * Facility Commitment) / 100.

Example: We have prefilled Facility commitment as 1,00,000 and they have 3 portfolios 

Prefilled Portfolio values

P1 → 10% → 10,000

P2 → 20% → 20,000

P3 → 70% → 70,000

Now we delete two portfolios P2 and P3



Now we re-add one of the deleted portfolio

New Portfolio values

P1 → 20% → 10,000

P2 → 10% → 50,000



Now we decrease the the facility commitment amount to 10,000

New Portfolio values

P1 → 20% → 2,000

P2 → 10% → 1,000

P3 → 60% → 6,000

Test Case 5: For unfunded facility edit allocation amount for individual portfolio allocations and delete two of the allocation portfolio then re add one of the deleted portfolios  then increase the facility commitment amount(upscaling).

Description: We will change the portfolio allocation amount then delete two portfolios then re-add one of the deleted portfolio with updated amount then increase the commitment amount

Expected Behavior:

The distribution % for each allocated portfolio recalculates on the fly when their allocation amount changes based on formula ( Amount allocated to portfolio / Facility Commitment) * 100 and add allocation button is shown if there is some remaining commitment and deleted portfolios are removed.

On clicking add allocation we can re-add one of the deleted portfolios.

When commitment amount increases the distribution% for each allocated portfolios remains whatever was calculated in previous steps but the allocated amount increases for these allocated portfolios based on formula ( Percentage allocated to portfolio * Facility Commitment) / 100.

Example: We have prefilled Facility commitment as 1,00,000 and they have 3 portfolios

Prefilled Portfolio values

P1 → 10% → 10,000

P2 → 20% → 20,000

P3 → 70% → 70,000

Delete P2 and P3

P1 → 10% → 10,000



Re-add one of the deleted portfolio

P1 → 10% → 10,000

P2 → 50% → 50,000



increase facility commitment to 1,00,00,000

P1 → 10% → 10,00,000

P2 → 20% → 50,00,000



Test Case 6: For funded facility edit allocation amount for individual portfolio allocations and increase the facility commitment amount(upscaling).

Description: We will change the portfolio allocation amount then increase the commitment amount and we cannot delete funded portfolios.

Expected Behavior:

The distribution % for each allocated portfolio recalculates on the fly when their allocation amount changes based on formula ( Amount allocated to portfolio / Facility Commitment) * 100 and add allocation button is shown if there is some remaining commitment.

When commitment amount increases the distribution% for each allocated portfolios remains whatever was calculated in previous steps but the allocated amount increases for these allocated portfolios based on formula ( Percentage allocated to portfolio * Facility Commitment) / 100.

Funded amount for each portfolio

Funded amount for facility - 10000

Decreasing Facility commitment to less than Funded amount for facility

Decreasing allocated portfolio amount to less than funded amount of individual portfolio

Assigning Portfolio with amount more than total commitment allows

Example: We have prefilled Facility commitment as 1,00,000 and they have 2 portfolios

Prefilled Portfolio values

P1 → 10% → 10,000

P2 → 90% → 90,000

Increase funded amount to 10,00,000

Portfolio changes to

P1 → 10% → 1,00,000

P2 → 90% → 9,00,000

Test Case 7: For funded facility edit allocation amount for individual portfolio allocations and decrease the facility commitment amount(downscaling).

Description: We will change the portfolio allocation amount then decrease the commitment amount and we cannot delete funded portfolios.

Expected Behavior:

The distribution % for each allocated portfolio recalculates on the fly when their allocation amount changes based on formula ( Amount allocated to portfolio / Facility Commitment) * 100 and add allocation button is shown if there is some remaining commitment.

When commitment amount decreases the distribution% for each allocated portfolios remains whatever was calculated in previous steps but the allocated amount decreases for these allocated portfolios based on formula ( Percentage allocated to portfolio * Facility Commitment) / 100.

Example: We have prefilled Facility commitment as 1,00,000 and they have 2 portfolios

Prefilled values

P1 -> 10,000

P2 → 90,000



Decrease Facility commitment to 10,000

Decreasing Facility commitment to 1000

Test Case 8: Edit allocated portfolio amount for funded facility less than their individual funded commitment and check if frontend validations are working.

Partially allocated facility Scenarios.

Test Case 1: Edit facility commitment amount for unfunded facility by increasing the facility commitment (upscaling) .

Description: We will increase the facility commitment amount .

Expected Behavior:

The allocated amount for each allocated portfolios remains as it is but the distribution% increases for these allocated portfolios based on formula ( Percentage allocated to portfolio / Facility Commitment) * 100.

Example: We have prefilled Facility commitment as 10,000 and they have 3 portfolios 

Prefilled Portfolio values

P1 → 10% → 1,000

P2 → 20% → 2,000

P3 → 60% → 6,000

Now we increase Facility commitment to 1,00,000.

New Portfolio values

P1 → 1% → 1,000

P2 → 2% → 2,000

P3 → 6% → 6,000

Prefilled screenshots



increase facility commitment amount to 1,00,000



Test Case 2: Edit facility commitment amount for unfunded facility by decreasing the facility commitment (downscaling) .

Prefilled facility data.





Facility data after downscaling

Facility data after invalid downscaling

Test Case 3: Edit facility commitment amount for unfunded facility and check how effective date changes.

Initial effective date

Changed facility commitment amount

Test Case 4: User can only select effective date from range of origination date to current date.



Test Case 5: User selects effective date as back date and save it

Then the user will be seeing latest date as effective date when the edit facility form is reopened and back date effective date will be applicable for transactions done after that effective date with allocations percentage applied based on what was save with that effective date and user will be seeing latest one.

Test Case 6:

User changes facility commitment and switches directly to allocation tab then amount will be updated - for full allocation and percentage changes for partial allocation.

Test Case 7:

User deletes one of the existing portfolios related to same lender(organization) then submits. Then when user reopens the form only that portfolio is deleted not the other one having same organization linked to it.

































