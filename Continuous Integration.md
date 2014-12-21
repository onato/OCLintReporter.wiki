It is useful to have Jenkins or another continuous integration server automatically generate and archive the reports for you.

If you are working on a large software project it is likely divided into a number of modules. It is useful to report issues on a per module basis.

You can use the following shell script to archive and generate the JSON reports for you.

```bash 
cp $WORKSPACE/Path/To/compile_commands.json .
REPORTER="json"
PATH=/Applications/oclint/bin:$PATH

createNewArchiveDirectory() {
  REPORTS_DIR=$CODE_SMELLS_DIR"reports/"
  ARCHIVE_DIR=$REPORTS_DIR"archive/"
  LAST_DIR=`ls -l $ARCHIVE_DIR | egrep '^d' | grep -oE '[^ ]+$' | sort -rg | head -1`
  if [ -z "$LAST_DIR" ]
  then
    LAST_DIR=0
  fi
  NEW_DIR=$ARCHIVE_DIR`expr $LAST_DIR + 1`
  mkdir $NEW_DIR
}

lintDirectories() {
  REPORTER_NAME="$1"
  for dir in $DIRS
  do
    directory=${dir%?}
    REPORT_NAME=`basename $directory`
    REPORT_LOCATION=$REPORTS_DIR$REPORT_NAME.$REPORTER
    if [ -f $REPORT_LOCATION ]; then
      mv $REPORT_LOCATION $NEW_DIR
      echo mv $REPORT_LOCATION $NEW_DIR
    fi

    date

    oclint-json-compilation-database --exclude _ -v -i $WORKSPACE/$directory -- -rc=LONG_LINE=150 oclint_args "-report-type $REPORTER -o $REPORT_LOCATION -max-priority-1=9999 -max-priority-2=9999 -max-priority-3=9999"
  done
}

CODE_SMELLS_DIR=/Library/Server/Web/Data/Sites/Default/OCLintReporter/
createNewArchiveDirectory

DIRS=$(ls -pd Modules/* | grep "/$")
DIRS+=" OtherModule1/"
DIRS+=" OtherModule2/"
lintDirectories $DIRS

```
