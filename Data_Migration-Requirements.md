### Functional Requirements:

	1. Files to be exported:
		• export selected tables (actor, film, category) from the source Sakila database.
		• The destination DB named : Sakila database
		• No data loss or corruption
		
	2. Data Manipulation:
		• Before migration, some manipulations in the actor table is needed:
			○ Add a new emails column
			○ Match the access-codes with actor-id and add access-id column to actor table
			○ The procedure for data manipulation should scalable.
		
	3. Data Transfer:
		• securely transfer for exporting the selected tables (SQL dump files from the source VM to the destination VM) --> using scp
		
	4. Schema Validation:
		• The system must ensure the database schema in the destination database matches with source DB.
		
	5. Process Visibility and error handling:
		• Solution can handle errors during the export, transfer, and import processes, 
		• logging any issues related to migration process and resources.
		
	6. Database Connectivity:
		• Connect to both the source and destination databases using provided user credentials.
		
	
### Non-Functional Requirements


	1. Performance:
		• Migration process must be completed within an acceptable time frame to minimize down time.
		• not exceeding 30 minutes for the entire operation 
			○ assuming standard network conditions and hardware capabilities.
		
	2. Security:
		• Data in transit between the source and destination VMs must be encrypted.
		• Only authorized users can perform the migration.
	
	3. Scalability:
		• Migration approach should be scalable to accommodate larger datasets without significant increases in migration time.
	
	4. Usability:
		• Migration process should be executable with minimal steps.
		• Can easily executed by an administrator.
	
	5. Reliability:
		• Ensure high success rate for migrations, 
		• Mechanisms to verify data integrity after migration is desirable.
	
	6. Maintainability:
		• Migration scripts and any associated documentation should be maintainable, 
		• Clear comments and documentation should be provided for future modifications or troubleshooting.
