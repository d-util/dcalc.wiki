The newest feature in dcalc, version 0.12-beta.0, has added a live world population counter.<br>
It uses a simple <abbr title="Linear Regression">"LinReg"</abbr> equation.<br><br>
<i>p<sub>w</sub> = 8188828110 + (round(days_since_2000 * 362759) - round(days_since_2000 * 170934))</i><br>
This static algorithm is pretty similar to the reliable live data estimates from <a href="https://www.worldometers.info">Worldometer</a> and the United Nations 2024 Revision.<br>

<h3>Population History</h3>
<table>
<thead>
<tr><td colspan="2" style="text-align:center">Past 10 Years (un2024)</td></tr>
<th>Year</th><th>Population</th></thead>
<tbody>
<tr><td>2024</td><td>8,161,972,572</td></tr>
<tr><td>2023</td><td>8,091,734,930</td></tr>
<tr><td>2022</td><td>8,021,407,192</td></tr>
<tr><td>2021</td><td>7,954,448,391</td></tr>
<tr><td>2020</td><td>7,887,001,292</td></tr>
<tr><td>2019</td><td>7,811,293,698</td></tr>
<tr><td>2018</td><td>7,729,902,781</td></tr>
<tr><td>2017</td><td>7,645,617,954</td></tr>
<tr><td>2016</td><td>7,558,554,526</td></tr>
<tr><td>2015</td><td>7,470,491,872</td></tr>
<tr><td>2014</td><td>7,381,616,244</td></tr>
</tbody>
</table>