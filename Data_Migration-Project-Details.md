The project is about migrating a database from VM_source to VM_destination. Some data manipulation is also involved. The diagram below shows a high-level approach of the migration process.

<br>

![drawio_drawing_XML (6)](https://github.com/mehranzbh/Portfolio/assets/66390104/37cc86aa-9530-43a8-a569-6df1d9e73968)

<br>

The VMs are:  
- Source : Ubuntu Source  
- Destination: Ubuntu APP  

![image](https://github.com/mehranzbh/Portfolio/assets/66390104/bd968ad6-35bc-4fe7-9c34-8701439246e9)


<br>

In the page below, the migration requirments (funtional and non-funtional) are addressed:

[Data_Migration Requirements](https://github.com/mehranzbh/Portfolio/wiki/Data_Migration-Requirements)

<br>

The steps taken for this migration are listed, as well as some considerations during the migration process:
<br>
![image](https://github.com/mehranzbh/Portfolio/assets/66390104/5f36be68-bd2b-488f-af69-799e6161386b)
<br>
<br>
To access the related file, you can visit the link below:  
https://github.com/mehranzbh/Portfolio/tree/main/Data_Migration_Files
<br>
this folder contains:
- Sakila Database
- access-code.csv (it is a flat file that is added to the database during the migration by matching the actor_ID)
- manipulation_script.py (which includes connecting to DB using mysql.connector and makes changes programmatically)
<br>
End of the page!