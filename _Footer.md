open("")打開一個文件
read()讀取一個文件
print()將一個結果顯示出來
.splitlines()將各行內容塞進數列資料型別中
result_g = []如果設定的一個值沒有值先用空數列代替
for line in group:典型的for循環重複指令
line.split(",")[:-1] 代表去除數列的最後一個數字 
for m in sline:
    result_g.append(m)
#container3 <= len(sline)
for m in registered: if m not in result_g: print(m)