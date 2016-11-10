While use of the object-oriented features of PHP takes a back seat to arrays for reasons of performance, advantage of OO features is taken where it makes sense.  

An example is the implementation of specific taxonomy support.  The [XBRL](XBRL) class handles most of of the requirements of all taxonomies but there can be some taxonomy 

specific features or omissions than need to be plugged. For example, the namespaces used are likely to be different as is the file structure of the taxonomies.</p>

<p>Even if the core XBRL class handles the needs of a specific taxonomy, having class for that taxonomy 
means it is named.  At the time of writing the following taxonomy classes which inherit from XBRL have been created:</p>

<table>
	<colgroup>
		<col width="140px" />
		<col width="auto" />
	</colgroup>
	<thead>
		<tr>
			<th>Class</th>
			<th>Comment</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>XBRL_UK_GAAP</td>
			<td>UK GAAP taxonomy implementation</td>
		</tr>
		<tr>
			<td>XBRL_UK_FRC</td>
			<td>xbrl.frc.org.uk (2014) implementation</td>
		</tr>
		<tr>
			<td>XBRL_UK_AE</td>
			<td>UK Companies House Audit Exempt taxonomy</td>
		</tr>
		<tr>
			<td>XBRL_US_GAAP_2015</td>
			<td>Main US GAAP (SEC) taxonomy</td>
		</tr>
	</tbody>
</table>

