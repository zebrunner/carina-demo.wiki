### Configuration properties
There are multiple properties files located in src/main/resources:
* _api.properties
* _config.properties
* _database.properties
* _email.properties
* _testdata.properties


All project configuration properties are located in **_config.properties** file. In the table below we are providing description for most of parameters:
<table> 
	<tr>
		<th>Attribute</th>
		<th>Meaning</th>
                <th>Default value</th>
		<th>Example</th>
	</tr>
	<tr>
		<td>url</td>
		<td>Base application URL</td>
		<td>{must_override}</td>
		<td>http://carina.com/</td>
	</tr>
	<tr>
		<td>browser</td>
		<td>Browser for testing</td>
		<td>chrome</td>
		<td>chrome / firefox / iexplore</td>
	</tr>
	<tr>
		<td>selenium_host</td>
		<td>Selenium server host</td>
		<td>{must_override}</td>
		<td>http://localhost:4444/wd/hub</td>
	</tr>
	<tr>
		<td>app_version</td>
		<td>Application version for reporting</td>
		<td>n/a</td>
		<td>Carina Release 1.2.5</td>
	</tr>
	<tr>
		<td>locale</td>
		<td>Locale for testing</td>
		<td>US</td>
		<td>GB,DE,FR</td>
	</tr>
	<tr>
		<td>implicit_timeout</td>
		<td>Implicit timeout in seconds to wait for element</td>
		<td>10</td>
		<td>Integer</td>
	</tr>
	<tr>
		<td>retry_timeout</td>
		<td>Timeout between calling HTML DOM for the element</td>
		<td>2</td>
		<td>Integer</td>
	</tr>
	<tr>
		<td>auto_screenshot</td>
		<td>Global switch for taking screenshots</td>
		<td>true</td>
		<td>Boolean</td>
	</tr>
	<tr>
		<td>take_only_fail_screenshot</td>
		<td>Take only one screenshot of failed step</td>
		<td>false</td>
		<td>Boolean</td>
	</tr>
	<tr>
		<td>keep_all_screenshots</td>
		<td>Keep screenshots even for passed tests</td>
		<td>false</td>
		<td></td>
	</tr>
	<tr>
		<td>report_url</td>
		<td>Direct HTTP link to Jenkins workspace report folder</td>
		<td>n/a</td>
		<td>http://localhost:8888/job/my project/ws/reports/screenshots</td>
	</tr>
	<tr>
		<td>max_screen_history</td>
		<td>Max number of reports in history</td>
		<td>10</td>
		<td>Integer</td>
	</tr>
	<tr>
		<td>jira_url</td>
		<td>JIRA base URL for direct links with bugs description</td>
		<td>n/a</td>
		<td>https://jira.carina.com/browse/</td>
	</tr>
	<tr>
		<td>email_list</td>
		<td>Comma-separated list of emails for reports</td>
		<td>{must_override}</td>
		<td>u1@gmail.com,u2@gmail.com</td>
	</tr>
	<tr>
		<td>sender_email</td>
		<td>Gmail account for reports sending</td>
		<td>{must_override}</td>
		<td>carina.qareport</td>
	</tr>
	<tr>
		<td>sender_pswd</td>
		<td>Gmail password for reports sending</td>
		<td>{must_override}</td>
		<td>pwd123</td>
	</tr>
	<tr>
		<td>jenkins_url</td>
		<td>Jenkins URL for job reference in report</td>
		<td>NULL</td>
		<td>http://localhost:8080</td>
	</tr>
	<tr>
		<td>jenkins_job</td>
		<td>Name of Jenkins job for the reference in report</td>
		<td>NULL</td>
		<td>carina-demo</td>
	</tr>
</table>

### Environment specific configuration