After facing many issues installing ROracle, so summarizing the steps here that finally worked for me. Could be of use to someone

1. Ensure that **Oracle client** is installed
How to check: - you can check if the following folders are available(based on oracle version, your path might be slightly different)\
`"C:\\oracle64\\product\\11.2.0\\client_1\\oci\\include"`\
`"C:\\oracle64\\product\\11.2.0\\client_1\\bin"`\

Note: If you are using SQL developer to access Oracle database, that doesn't necessarily mean that you have Oracle client already installed.

check if environment variables OCI_INC, OCI_LIB64 are persent. 
If not, use the following(be sure to provide the correct location) code to set the environment variables from within R. You can also set the enivronment variables directly in Windows(via control panel)\

`Sys.setenv(OCI_INC = "C:\\oracle64\\product\\11.2.0\\client_1\\oci\\include")`\
`Sys.setenv(OCI_LIB64 = "C:\\oracle64\\product\\11.2.0\\client_1\\bin")`\
____
2. In R ensure that **Devtools** package is installed
____
3. In R ensure that **Rtools** package is installed
How to check: find_rtools(), should return TRUE if your Rtools installation is successful
You can refer this handy guide to install Rtools - http://jtleek.com/modules/01_DataScientistToolbox/02_10_rtools/#4
____
4. In R ensure that **DBI** package is installed
____
5. Finally you are now ready to install **ROracle**

``install.packages("ROracle")``

____
If you still face errors consult CRAN or this page http://nevilleandrade.blogspot.co.uk/2015/03/installing-and-using-roracle-in-r.html
