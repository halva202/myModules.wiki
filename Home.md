Welcome to the myModules wiki!

хочу упростить код:

в js коде некоторые переменные прописал по 4 раза. 
хочется, чтобы одни и те же переменные надо было бы объявить только один раз

код:
https://github.com/halva202/myModules/tree/master/passwordConfirm

например, index.html

хотелось бы строчки 43-45, 57-59 67-69 закомментировать, чисто чтобы 
	
	var password = document.getElementById('password').value;
	var passwordConfirm = document.getElementById('passwordConfirm').value;
	var patternPassword = /(?=.*[0-9])(?=.*[a-zA-Z])[0-9a-zA-Z!@#$%^&*]{5,}/g;
	
были на 37-39 строчках и были бы доступны глобально внутри всех функций.

could you help me?
