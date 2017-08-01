**1. iframe tag can be used to create two side by side tables in one page.**

    <apex:page >
        <apex:form >
        
            <apex:iframe src="/apex/pageOne" scrolling="true" id="Iframe1" width="50%"/>
        
            <apex:iframe src="/apex/pageTwo" scrolling="true" id="Iframe2" width="50%"/>
       </apex:form>
    </apex:page>

**2. Use HTML tags to show two tables in one single page**

    <apex:page>
	<table>
		<tbody>
			<tr>
				<td>
					<apex:include pageName="page1">
						
					</apex:include>
				</td>
				<td>
					<apex:include pageName="page2">
						
					</apex:include>
				</td>
			</tr>
		</tbody>
	</table>
    </apex:page>