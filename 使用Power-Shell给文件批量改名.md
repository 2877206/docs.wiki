1.设置当前路径

[Environment]::CurrentDirectory = $pwd

2.批量改名

 foreach ($i in (dir .)){ $i.MoveTo("JUNIOR_"+$i.Name); }