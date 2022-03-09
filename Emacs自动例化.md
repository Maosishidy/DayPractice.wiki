调用emacs自动例化
在需要自动生成的地方添加

/*AUTOARGS*/

/*AUTORESET*/

/*AUTOREG*/

/*AUTOWIRE*/

/*AUTOINST*/

/*AUTOINSTPARAM*/

等等



命令行模式下

添加例化、自动生成wire、reg、reset、args等



:!emacs --batch <filename.v> -f verilog-batch-auto


删除例化、自动生成的wire、reg、reset、args等



:!emacs --batch <filename.v> -f verilog-batch-delete-auto