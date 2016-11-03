******1. Download a html file from the internet and change to xml file: ******

for x in *.utf8; do
  mv -- "$x" "$x.xml"   
done

******2. Convert to utf8:******

Change encoding of file

for file in *.xml; do
     iconv -f gb2312 -t UTF-8 $file > $file.utf8
done


******3. If necessary, and file garbled, add in BOM:******

(printf "\357\273\277";cat File1) > File2

for file in *.xml; do
 (printf "\357\273\277";cat $file) > $file.new; done

******4. Then change the filename to xml ( although may be necessary to do before the BOM)******


for x in *.utf8; do
  mv -- "$x" "$x.xml"  
done


******5. Strip file of html tags******

for file in *.xml; do sed 's/<[^>]*>//g' $file > $file.new; done


******6. Add the id line FIRST:******

*** It will say it doesn’t recognise it but it puts it in anyways 

***PUT UNIQUE WORD IN ID BESIDE VARIABLE

newVar=1


for file in *.xml; do
 echo "<field name='id'>$newVar</field>" | cat - $file > temp && mv temp $file; newVar=$(($newVar + 1 )); done


******7. Add <add> <doc> ******

for file in *.xml; do
echo "<add><doc>" | cat - $file > temp && mv temp $file; done


******8. Add </field></doc></add>******

for file in *.xml; do
echo "</field></doc></add> ">> $file; done


******9. Add in the text field tag to the third line:******

for file in *.xml; do
 sed -e '3s/$/<field name="text">/' $file > $file.new
 done


******10. Change file names to numbers ******

__ don’t have a space between ’cnt’ and the equals sign or it will delete all files __

cd ./directory
cnt=1
for fname in *
do
    mv $fname file${cnt}.avi
    cnt=$(( $cnt + 1 ))  

done

