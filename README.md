<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>CalcZip 계산기</title>
</head>
<body>

<h1>CalcZip - 계산기 모음</h1>

<p>간단한 계산기를 제공합니다.</p>

<hr>

<h2>키 예상 계산기</h2>
아빠 키 <input id="f"> cm<br>
엄마 키 <input id="m"> cm<br>
<select id="g">
<option value="m">남자</option>
<option value="f">여자</option>
</select>
<button onclick="h()">계산</button>
<p id="r"></p>

<script>
function h(){
let f=+document.getElementById("f").value;
let m=+document.getElementById("m").value;
let g=document.getElementById("g").value;
let r=(g=="m"?(f+m+13):(f+m-13))/2;
document.getElementById("r").innerText="예상 키: "+r.toFixed(1)+" cm";
}
</script>

<hr>

<p>
이 계산기는 참고용입니다.<br>
전문적인 판단을 대신하지 않습니다.
</p>

</body>
</html>
