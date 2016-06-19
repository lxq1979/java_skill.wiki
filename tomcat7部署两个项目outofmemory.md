bin目录下 catalina.bat下改


rem ----- Execute The Requested Command ---------------------------------------

#在这个位子加下面两行
set JAVA_OPTS=%JAVA_OPTS% -Xms512m -Xmx1024m -XX:CompileThreshold=8000 -XX:PermSize=512m -XX:MaxPermSize=1024m -Xverify:none -da

echo Using JAVA_OPTS:    %JAVA_OPTS%


echo Using CATALINA_BASE:   "%CATALINA_BASE%"