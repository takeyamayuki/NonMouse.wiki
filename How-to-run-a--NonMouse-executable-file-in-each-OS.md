# English

Download the binary that matches your OS from the release. Then unzip it and follow the steps below.

## Windows 
![image](https://user-images.githubusercontent.com/22733958/132952932-a0001c1b-b28b-44be-a7bd-30755ae8ca94.png)  
Run NonMouse.exe

## Mac 
† On mac, I would recommend running it as python, as it will give better performance. 30fps camera on python will be 12fps on mac in the executable file.

First, run `brew install tcl-tk` in the terminal. 

<img width="400" alt="スクリーンショット 2021-09-12 午前0 21 58" src="https://user-images.githubusercontent.com/22733958/132952856-21526499-14c0-4548-8b9d-17235373bfd0.png">    

Next, run NonMouse in the folder, then the following screen will appear, click OK.  

<img width="372" alt="スクリーンショット 2021-09-11 午後11 56 39" src="https://user-images.githubusercontent.com/22733958/132952245-36befc8c-d751-4665-980e-a2fd2d5c2424.png">  

Next, go to System Preferences, go to "Security and Privacy," open the "General" section, and click "Open As..." at the bottom.  

<img width="780" alt="スクリーンショット 2021-09-11 午後11 56 56" src="https://user-images.githubusercontent.com/22733958/132952272-0850fcd2-498a-45dd-a046-257742ff2adb.png">  

When the following screen appears, click "Open".  
<img width="372" alt="スクリーンショット 2021-09-11 午後11 57 08" src="https://user-images.githubusercontent.com/22733958/132952293-72de3d98-4164-425e-a479-d2b423d4e428.png">  

This still doesn't allow the app to access the camera and mouse cursor, so go to System Preferences and under "Privacy" in "Security and Privacy", in the "Accessibility" and "Camera" sections, add a terminal as shown below.  

<img width="780" alt="スクリーンショット 2021-09-12 午前0 02 20" src="https://user-images.githubusercontent.com/22733958/132952303-60625f12-ab31-4480-a0f9-31e5bb302333.png">  
<img width="780" alt="スクリーンショット 2021-09-12 午前0 02 31" src="https://user-images.githubusercontent.com/22733958/132952309-e400f479-c082-456f-a82c-bd71f5ba15a9.png">  
    
Lastly, run `sudo /path/to/NonMouse` in the terminal. Please change `/path/to/NonMoue` according to your personal environment.　If you download it normally, you will get `/Users/XXX/Downloads/mac-x86_64-0.3.0/NonMouse` (XXX is your user name).

Next time, just `sudo /path/to/NonMouse` to run it. 

## Linux
Run it as a python file.
 

# 日本語

リリースからOSに合わせたバイナリをダウンロードしてください。そして、解凍して、以下の手順に従います。

## Windows  
![image](https://user-images.githubusercontent.com/22733958/132952932-a0001c1b-b28b-44be-a7bd-30755ae8ca94.png)  
   
を実行。
## Mac  
†　macにおいてはpythonとして実行したほうが性能が出るので、そちらをおすすめします。pythonだと30fpsでるカメラでも、実行可能ファイルでは、macだと12fps程度になってしまいます。

まず、ターミナルで`brew install tcl-tk`を実行。  

<img width="400" alt="スクリーンショット 2021-09-12 午前0 21 58" src="https://user-images.githubusercontent.com/22733958/132952856-21526499-14c0-4548-8b9d-17235373bfd0.png">  

次に、リリースフォルダー内のNonMouseを実行。すると、以下の画面が出るので、OKをクリック 
 
<img width="372" alt="スクリーンショット 2021-09-11 午後11 56 39" src="https://user-images.githubusercontent.com/22733958/132952245-36befc8c-d751-4665-980e-a2fd2d5c2424.png"> 
 
次に、システム環境設定から「セキリュティとプライバシー」の「一般」の項目を開いて、一番下の「このまま開く」をクリック  

<img width="780" alt="スクリーンショット 2021-09-11 午後11 56 56" src="https://user-images.githubusercontent.com/22733958/132952272-0850fcd2-498a-45dd-a046-257742ff2adb.png">  

以下の画面が出るので、「開く」をクリック  

<img width="372" alt="スクリーンショット 2021-09-11 午後11 57 08" src="https://user-images.githubusercontent.com/22733958/132952293-72de3d98-4164-425e-a479-d2b423d4e428.png">  

これでも、アプリがカメラとマウスカーソルにアクセスできないので、システム環境設定から「セキリュティとプライバシー」の「プライバシー」で、「アクセシビリティ」と「カメラ」の項目において、以下のようにターミナルを追加。  

<img width="780" alt="スクリーンショット 2021-09-12 午前0 02 20" src="https://user-images.githubusercontent.com/22733958/132952303-60625f12-ab31-4480-a0f9-31e5bb302333.png">  

<img width="780" alt="スクリーンショット 2021-09-12 午前0 02 31" src="https://user-images.githubusercontent.com/22733958/132952309-e400f479-c082-456f-a82c-bd71f5ba15a9.png">    
   
最後に、ターミナルで `sudo /path/to/NonMouse` を実行します。なお、`/path/to/NonMoue`は各自の環境に合わせて変更してください。普通にダウンロードすれば、`/Users/XXX/Downloads/mac-x86_64-0.3.0/NonMouse`(XXXは自分のユーザー名です)

次からは、`sudo /path/to/NonMouse`だけで実行できます。 

## Linux  
pythonファイルとして実行してください。