##Welcome to the adminpackage4r wiki!

##RoadMap

##0.2
* Write Packages infos to a Table on PostgreSQL
* Write Packages infos to a TXT File (Use write.table)
* Create a Dashboard with R Packages in Pentaho

##Codes to use:


installed.packages.data = installed.packages()<BR>
head(installed.packages.data)<BR>
packages<-installed.packages.data[,1]<BR>
is.element("sqldf", packages)<BR>