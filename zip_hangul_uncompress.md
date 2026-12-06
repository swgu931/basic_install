# Windows에서 만든 zip 파일은 파일명이 **CP949(EUC-KR)**로 저장되는 경우가 많습니다. Ubuntu는 이 파일명을 UTF-8로 읽기 때문에 한글이 깨집니다. 아래 방법 중 하나를 쓰면 됩니다.

unzip -O cp949 파일명.zip
# 특정 폴더에 풀기
unzip -O cp949 파일명.zip -d 대상폴더


