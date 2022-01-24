# Intro
This file is to set up or regenerate the database. It auto-populates some fictional data for testing along with entering the real, default data. In the case that the database is deleted because of testing, this script will recreate it. Follow the menu to customize what is included in the database.

# Run
Be sure to delete the old database first when generating a new one. <br>
Run `go run dbGenerator.go`

# Modes
0: Development-Ready - This version is a clear database with only "constant" data, such as class names <br>
1: Testing - This version is loaded with fictional data to test application features
