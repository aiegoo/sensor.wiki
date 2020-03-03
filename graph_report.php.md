<?php
$deviceIndex = $_GET['deviceIndex'];
$type = $_GET['type'];
$startDate = $_GET['startDate'];
$endDate = $_GET['endDate'];

if(empty($deviceIndex)) $deviceIndex = 651;
if(empty($type)) $type = "ANGLE";
if(empty($startDate))
{
	$startDate = date("Y-m-d", time()-(86400*1)); // 1 day
	$endDate = date("Y-m-d");
}
?>
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8" />

	<!-- jquery from remote url -->
	<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>

	<!-- plot.ly -->
	<script src="https://cdn.plot.ly/plotly-latest.min.js"></script>

	<style>
	body, html { padding:0; margin:0; }

	/* layout */
	#contentBase {
		font-size: 13px;
		width: 100%;
		height: 100%;
	}

	#loadingScreen {
		position: absolute;
		z-index: 32767;
		left: 0;
		top: 0;
		width: 100%;
		height: 100%;
		background: rgba(0,0,0,0.5);
	}

	#loadingScreen span {
		text-align: center;
		font-size: 14px; 
		position: absolute; 
		left: 50%;
		top: 50%; 
		width: 390px;
		margin-left: -200px;
		margin-top: -30px;
		padding: 10px;
		background-color: #fff;
		border-radius: 5px;
	}

	/* table 2: search header */
	.searchTable {
		border: 1px solid #ccc; 
		margin: 10px; 
		overflow: auto;
		background-color: #eee;
	}

	.searchTable th {
		background-color: #eaeaea;
		padding: 5px;
	}

	.searchTable td {
		padding: 5px;
		background-color: #fff;
	}

	.searchTable input, .searchTable select {
		padding: 3px;
	}

	.searchTable button {
		min-width: 50px;
		padding: 3px 4px;
	}

	/* graph */
	.graphBody {
		/* width:1880px;
		height:280px; */
		border:1px solid #ccc;
		margin:10px;
		background-color:#fff;
	}
	</style>
</head>

<body>

<script>
// RAW DATA URL
var rawDataURL = 'http://usn.lightup.co.kr/olorasys/cultasset/datatable_csv.php?type=<?php echo $type?>&startDate=<?php echo $startDate?>&endDate=<?php echo $endDate?>&deviceIndex=';
var xField = 'registDate';
// var yField = 'data1';

<?php
$graphMode = "line";
$data1desc = "";
$data2desc = "";

if($type == "CRACK")
{
	$data1desc = "균열(mm)";
}
else if($type == "DISTANCE")
{
	$data1desc = "균열 평균(mm)";
}
else if($type == "TEMPHUMI")
{
	$data1desc = "온도(℃)";
	$data2desc = "습도(%)";
}
else if($type == "INCLINOMETER")
{
	$data1desc = "기울기(X)";
	$data2desc = "기울기(Y)";
}
else if($type == "ANGLE")
{
	$data1desc = "X축 평균";
	$data2desc = "Y축 평균";
}
else if($type == "OSCILLATION")
{
	$data1desc = "평균진동(mm/s<sup>2</sup>)";
	$graphMode = "scatter";
}
?>

function prepData(deviceIndex, rawData) {
    var x = [];
    var y = [];
    var y2 = [];
    var type = "<?php echo $graphMode?>";

    rawData.forEach(function(datum, i) {
		x.push(new Date(datum[xField]));
		y.push(datum['data1']);

		// 구기울기, 온습도
		if("<?=$type?>" == "INCLINOMETER" || "<?=$type?>" == "TEMPHUMI")
		{
			y2.push(datum['data2']);
		}

		// 신기울기
		else if("<?=$type?>" == "ANGLE")
		{
			y2.push(datum['data2']);
		}

		i++;
    });

    return [{
        mode: 'lines',
		x: x, y: y,
		name: '<?php echo $data1desc?>',
		type: type }
<?php
	// 구기울기, 신기울기,  온습도
	if($type == "INCLINOMETER" || $type == "ANGLE" || $type == "TEMPHUMI")
	{
?>
		,
		{   mode: 'lines',
				x: x, y: y2,
			name: '<?php echo $data2desc?>',
			type: type }
<?php
	}
?>
    ]; // END return
} // END prepData()

function drawData(name, deviceIndex)
{
	Plotly.d3.csv(rawDataURL + deviceIndex, function(err, rawData) 
	{
		if(err)
		{
			throw err;
		}

		var data = prepData(deviceIndex, rawData);

		var layout = {
			title: name + ', <?php echo $startDate?> ~ <?php echo $endDate?>',
			xaxis: {
				tickformat: "%Y-%m-%d %H:%M",
			},
			yaxis: {
				autotick: true,
<?php
if($type == "INCLINOMETER") echo "range: [-2, 2], ";
if($type == "ANGLE") echo "range: [-5, 5], ";
if($type == "CRACK") echo "range: [-10, 10], ";
if($type == "DISTANCE") echo "range: [-10, 10], ";
if($type == "TEMPHUMI") echo "range: [0, 100], ";
if($type == "OSCILLATION") echo "range: [0, 5],";
?>
				fixedrange: true,
				title: '<?php echo $data1desc?>'
			},
			yaxis2: {
				autotick: false,
<?php
if($type == "INCLINOMETER") echo "range: [-2, 2], ";
if($type == "ANGLE") echo "range: [-5, 5], ";
if($type == "TEMPHUMI") echo "range: [-30, 50], ";
?>
				overlaying: 'n',
				side: 'right',
				title: '<?php echo $data2desc?>'
			},
			type: '<?php echo $graphMode?>',
			showlegend: true,
			margin: { l: 45, r: 35, b: 35, t: 65, pad: 15 }
		};

		Plotly.plot('graph_' + deviceIndex, data, layout, {scrollZoom: false});
	});
} // END drawData()
</script>

<!-- loading popup -->
<div id="loadingScreen" style="display:none;">
	<span>데이터를 불러오고 있습니다. 잠시만 기다려 주세요...</span>
</div>

<div id="contentBase">
	<h3>▶ Device #<?php echo $deviceIndex?> 보고서용 그래프 출력 (본격자동그래프-3000)</h3>

	<!-- search form -->
	<form name="frmSearchForm" method="GET" action="graph_report.php">
		<table class="searchTable">
		<tr>
		<th>센서노드 번호 (deviceIndex)</th>
		<td>
			<input type="number" id="deviceIndex" name="deviceIndex" value="<?php echo $deviceIndex?>" />
		</td>
		<th>조회기간 (yyyy-MM-dd 형태 입력)</th>
		<td>
			<input type="text" id="startDate" name="startDate" value="<?php echo $startDate?>" /> ~ <input type="text" id="endDate" name="endDate" value="<?php echo $endDate?>" />
		</td>
		<th>센서 종류 선택</th>
		<td>
			<select name="type">
			<option value="ANGLE" <?=($type == "ANGLE" ? "selected" : "")?>>신기울기</option>
			<option value="INCLINOMETER" <?=($type == "INCLINOMETER" ? "selected" : "")?>>구기울기</option>
			<option value="DISTANCE" <?=($type == "DISTANCE" ? "selected" : "")?>>신이격</option>
			<option value="CRACK" <?=($type == "CRACK" ? "selected" : "")?>>구이격</option>
			<option value="TEMPHUMI" <?=($type == "TEMPHUMI" ? "selected" : "")?>>온습도</option>
			<option value="OSCILLATION" <?=($type == "OSCILLATION" ? "selected" : "")?>>신진동</option>
			</select>
		</td>
		<th>
			<button type="submit">조회</button>
			* 주의: 여러 번 누르지 마십시오. (폭발합니다!)
		</th>
		</tr>
		</table>
	</form>

	<!-- graph -->
	<div id="graph_<?=$deviceIndex?>" class="graphBody"></div>

	<script>
	$(document).ready(function() {
		drawData("Device #<?=$deviceIndex?>", <?=$deviceIndex?>);
	});
	</script>

</div>

</body>
</html>
