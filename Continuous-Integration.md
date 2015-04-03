It is useful to have Jenkins or another continuous integration server automatically generate and archive the reports for you.

If you are working on a large software project it is likely divided into a number of modules. It is useful to report issues on a per module basis.

Build your OCLint report as follows.

```bash 
#!/usr/bin/env bash

PATH=/Applications/oclint/bin:$PATH
TARGET_PATH=results
mkdir -p $TARGET_PATH

oclint-xcodebuild

oclint-json-compilation-database --exclude _ -v -- -rc=LONG_LINE=150 oclint_args "-report-type json -o $TARGET_PATH/report.json -max-priority-1=9999 -max-priority-2=9999 -max-priority-3=9999"
```

You can use the following shell script to archive and generate the JSON reports for you.

```bash 
#!/usr/bin/env bash

CODE_SMELLS_DIR=/Library/Server/Web/Data/Sites/Default/oclint/
REPORT_LOCATION="results/report.json"
REPORT_NAME=$(basename `pwd`)
REPORTER="json"
REPORTS_DIR=$CODE_SMELLS_DIR"reports/"
TARGET_REPORT_LOCATION=$REPORTS_DIR$REPORT_NAME.$REPORTER
ARCHIVE_DIR=$REPORTS_DIR"archive/"

PATH=/Applications/oclint/bin:$PATH

createNewArchiveDirectory() {
	LAST_DIR=`ls -l $ARCHIVE_DIR | egrep '^d' | grep -oE '[^ ]+$' | sort -rg | head -1`
	if [ -z "$LAST_DIR" ]
	then
		LAST_DIR=0
	fi
	NEW_DIR=$ARCHIVE_DIR`expr $LAST_DIR + 1`
	echo mkdir $NEW_DIR
	mkdir $NEW_DIR
}

copyReport() {
	date

	if [ -f $TARGET_REPORT_LOCATION ]; then
		if [ -f $TARGET_REPORT_LOCATION ]; then
			mv $TARGET_REPORT_LOCATION $NEW_DIR
			echo mv $TARGET_REPORT_LOCATION $NEW_DIR
		fi
		echo mv $REPORT_LOCATION $TARGET_REPORT_LOCATION
		mv $REPORT_LOCATION $TARGET_REPORT_LOCATION
	else
		echo "There was no report found at $REPORT_LOCATION"
	fi
}

createNewArchiveDirectory
copyReport

```
