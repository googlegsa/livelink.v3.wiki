<h1>Configure the connectorInstance.xml file</h1>

This page describes the advanced configuration properties in connectorInstance.xml.



## Prepare to edit connectorInstance.xml ##

The connector instance and the connectorInstance.xml file are interdependent. You cannot edit the connectorInstance.xml file until you create a connector instance, but you do not want to index content until you have edited the file. If you have already created a connector instance and need to edit the advanced configuration properties, then you may need to reset the connector traversal.

To create a new connector instance, edit connectorInstance.xml, and then start indexing content:

  1. In the GSA Admin Console, go to the Connectors page and add a connector instance.
  1. On the Add Connector page, you need to disable the traversal. There are two ways of doing this:
    * In GSA 6.2, you can select the **Disable traversal** check box.
    * In earlier versions, you can select a schedule from 1:00 AM to 1:00 AM.
  1. Click the **Save Configuration** button.
  1. Edit the connectorInstance.xml file in a text editor. The file is located in your Google connectors installation tree under Tomcat/webapps/connector-manager/connectors/Livelink\_Enterprise\_Server/_connector-name_.
  1. Edit the connector in the Admin Console, and enable the traversal:
    * In GSA 6.2, you can deselect the **Disable traversal** check box.
    * In earlier versions, you can select a schedule from 12:00 AM to 12:00 AM, or any non-empty interval.
  1. Click the **Save Configuration** button.

To edit connectorInstance.xml for an existing connector instance, and then reset the traversal:

  1. Edit the connectorInstance.xml file in a text editor. The file is located in your Google connectors installation tree under Tomcat/webapps/connector-manager/connectors/Livelink\_Enterprise\_Server/_connector-name_.
  1. In the GSA Admin Console, go to the Connectors page and click the Edit link for the connector instance.
  1. Click the **Save Configuration** button. You do not need to make any changes on the page.
  1. Click the Reset link for the connector instance, and then click OK in the popup dialog.

## Default connectorInstance.xml file ##

The default configuration file looks like this:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE beans PUBLIC "-//SPRING//DTD BEAN//EN" "http://www.springframework.org/dtd/spring-beans-2.0.dtd">
<beans>
    <!-- EDIT THIS BEAN DEFINTION WITH CUSTOM PROPERTY VALUES -->
    <bean id="Livelink_Enterprise_Server"
          class="com.google.enterprise.connector.otex.LivelinkConnector"
          parent="Livelink_Enterprise_Server_Defaults" 
          dependency-check="all" scope="prototype">

        <!-- SET CUSTOM PROPERTY VALUES HERE -->

    </bean>
</beans>
```

## Editing the file ##

The default values of the properties can be modified by inserting
the modified value into the file below the following line:
```
        <!-- SET CUSTOM PROPERTY VALUES HERE -->
```

For example, to set the windowsDomain property to "example", you
would add the following XML `property` element to the file:
```
        <!-- SET CUSTOM PROPERTY VALUES HERE -->
        <property name="windowsDomain" value="example"/>
```

The changes will take effect when you restart Tomcat or edit and
save the connector configuration in the GSA Admin Console.

### Map and list properties ###

In the cases where the property values are maps or lists, you can copy
the default values and add or remove entries. If you only want to add
new entries, it is simpler to use `merge="true"`. For example, to add
an entry to use Livelink /open URLs for documents, you can use the
following:

```
<property name="displayPatterns">
    <map merge="true">
        <entry key="144" value="/open/{0}" />
    </map>
</property>
```

## Configuration properties ##

The following table describes the configuration properties, the
equivalent Livelink properties, the possible values, and the
default value.

### Connection Properties ###

#### connection ####
The database connection to use.

<em>Livelink API:</em> <tt>connection</tt> parameter.

If the value is empty the default database connection, as
specified in the opentext.ini file, will be used.

<em>Default value:</em>
```
    <property name="connection" value=""/>
```

#### domainAndName ####
This property is based on the Livelink security parameter of the same name ("<tt>DomainAndName</tt>"), which has the boolean values <tt>FALSE</tt> and <tt>TRUE</tt>. The values are extended for the connector environment.

<dl>
<dt><tt>FALSE</tt>
<dd>Do no use the identity domain or the DNS-style domain.</dd>
<dt><tt>LEGACY</tt>
<dd>Do not use the identity domain, but allow DNS-style domains in
the username for authentication. This matches the previous behavior and is
the default value.</dd>
<dt><tt>AUTHENTICATION</tt>
<dd>Use the identity domain only for authentication.</dd>
<dt><tt>TRUE</tt></dt>
<dd>Use the identity domain for authentication and authorization.</dd>

For authentication, a DNS-style domain name in the username is preserved.
For example: <tt>johndoe@example.com</tt>. The configured
<tt>windowsDomain</tt> will also be used for authentication if no
domain appears in the identity or if such domains are disabled by setting
this property to <tt>FALSE</tt> or <tt>LEGACY</tt>.

For authorization, the DNS-style domains are not preserved and the
<tt>windowsDomain</tt> property is never used.

For ACLs and groups, in version 3.4 or later, the configured <tt>windowsDomain</tt>
property may be used if this property is set to any value other than <tt>TRUE</tt>.

<em>Default Value:</em>
<pre><code>    &lt;property name="domainAndName" value="legacy"/&gt;<br>
</code></pre>

<em>Since:</em> 2.8

<h4>windowsDomain</h4>
The Windows domain to use for authentication and access control.

<em>Livelink API:</em> <tt>userName</tt> parameter.

The Windows domain is prepended to the username of search users
for authentication. This value is not used for the Livelink
system administrator or the traversal user. This parameter will
always be used, whether authentication is done via HTTP
tunneling or not.

For ACLs and groups, in version 3.4 or later, this value <em>may</em> be used.
If this property is configured with a non-empty value, the <tt>domainAndName</tt>
property is not <tt>TRUE</tt>, the user or group is external (that is, synchronized 
from a directory server), and the user or group name does not already 
contain a domain name, then the value of this property will be prepended to the
user and group names in ACLs and group memberships.

<em>Default Value:</em>
<pre><code>    &lt;property name="windowsDomain" value=""/&gt;<br>
</code></pre>

<h3>HTTP Tunneling Properties</h3>

<h4>verifyServer</h4>
Specifies whether to verify the Web server's certificate when
the Use HTTPS property is set to true.

<em>Livelink API:</em> <tt>VerifyServer</tt> attribute in <tt>config</tt> parameter.

<em>Default Value:</em>
<pre><code>    &lt;property name="verifyServer" value="false"/&gt;<br>
</code></pre>

<h4>caRootCerts</h4>
The root certificates to use when verifying the Web server's
certificate.

<em>Livelink API:</em> <tt>CARootCerts</tt> attribute in <tt>config</tt> parameter.

This property is used only if HTTP tunneling is enabled
(through the livelinkCgi property), and the https and
verifyServer properties are both set to true. Each value in the
list may be either a Base64 encoded X.509 format certificate or a
path to a directory on the Connector Manager host which contains
one or more files containing such certificates.

<em>Default Value:</em>
<pre><code>    &lt;property name="caRootCerts"&gt;<br>
        &lt;list&gt;&lt;/list&gt;<br>
    &lt;/property&gt;<br>
</code></pre>

<h3>Separate Authentication Properties</h3>

<h4>authenticationConnection</h4>
The database connection to use.

<em>Livelink API:</em> <tt>connection</tt> parameter.

If the value is empty the default database connection, as
specified in the opentext.ini file, will be used.

<em>Default Value:</em>
<pre><code>    &lt;property name="authenticationConnection" value=""/&gt;<br>
</code></pre>

<h4>authenticationVerifyServer</h4>
Specifies whether to verify the Web server's certificate when
the authenticationHttps property is set to true.

<em>Livelink API:</em> <tt>VerifyServer</tt> attribute in <tt>config</tt> parameter.

<em>Default Value:</em>
<pre><code>    &lt;property name="authenticationVerifyServer" value="false"/&gt;<br>
</code></pre>

<h4>authenticationCaRootCerts</h4>
The root certificates to use when verifying the Web server's
certificate.

<em>Livelink API:</em> <tt>CARootCerts</tt> attribute in <tt>config</tt> parameter.

This property is used only if HTTP tunneling is enabled
(through the authenticationLivelinkCgi property), and the
authenticationHttps and authenticationVerifyServer properties are
both set to true. Each value in the list may be either a Base64
encoded x.509 format certificate or a path to a directory on the
Connector Manager host which contains one or more files containing
such certificates.

<em>Default Value:</em>
<pre><code>    &lt;property name="authenticationCaRootCerts"&gt;<br>
        &lt;list&gt;&lt;/list&gt;<br>
    &lt;/property&gt;<br>
</code></pre>

<h3>Indexing Properties</h3>

<h4>startDate</h4>
The earliest modification date for items to be indexed.

The repository is traversed in modification date order,
beginning with the earliest item. When a start date is specified,
the indexing begins with items modified on or after the start
date. Items with an earlier modification date will not be
indexed.

Start dates may be specified as date/time values using the
format "YYYY-mm-dd hh:mm:ss" or as date values using the
format "YYYY-mm-dd". For example, valid startDate values
are "2007-01-01 01:30:00" or "2007-01-01".

If the value is empty or cannot be parsed, all items will be
indexed.

<em>Default Value:</em>
<pre><code>    &lt;property name="startDate" value=""/&gt;<br>
</code></pre>

<h4>publicContentUsername</h4>
Indexed items that are accessible by this Livelink user are
marked as public documents. Public documents do not require
authentication or authorization.

If the value specified for this property matches the traversal
username (whether explicitly specified, or implicitly, as the
system administrator), then all indexed content will be marked as
public without checking permissions.

<b>Note: This property bypasses Livelink
security.</b> Items that are made public are shown in the search
results without authentication or authorization. The content of
these items is available through the "Cached" and "Text Version"
links. These items are not accessible within Livelink without
authentication unless you have a Livelink customization that makes
this possible.

<em>Default Value:</em>
<pre><code>    &lt;property name="publicContentUsername" value=""/&gt;<br>
</code></pre>

<h4>publicContentDisplayUrl</h4>
Specifies the Livelink URL which should be used in search
results which link to public documents.

If the value is empty, the value of the displayUrl property will
be used.

<em>Default Value:</em>
<pre><code>    &lt;property name="publicContentDisplayUrl" value=""/&gt;<br>
</code></pre>

<h4>excludedNodeTypes</h4>
Specifies the node types that you want to exclude from
indexing. Excluding a node type means that no items of that type
are indexed.

A comma-separated list of subtype numbers, optionally enclosed
by braces. This value may be copied from the
<tt>ExcludedNodeTypes</tt> parameter in the
<code>[LivelinkExtractor]</code> section of the opentext.ini file.

<em>Default Value:</em>
<pre><code>    &lt;property name="excludedNodeTypes"<br>
              value="137,142,143,148,150,154,161,162,201,203,209,210,211,345,346,361,374,431,441,3030004,3030201"/&gt;<br>
</code></pre>

<h4>excludedVolumeTypes</h4>
Specifies the volume types that you want to exclude from
indexing. Excluding a volume type means that no volumes of that
type or any of the items that the volumes contain are indexed.

This property is not hierarchical. Only items whose OwnerID
matches a volume of the excluded type will be excluded. Items in
non-excluded subvolumes will be indexed. To exclude entire
hierarchies, specify the items to be excluded by object ID rather
than type, using the excludedLocationNodes property.

By default, the Undelete workspace (subtype 402) is not
excluded. If the Undelete workspace is excluded, either here or by
object ID in excludedLocationNodes, then previously indexed
documents now in the Undelete workspace will be excluded by the
authorization checks.

A comma-separated list of volume type numbers, optionally
enclosed by braces. If this property is not specified, no volume
types are excluded from indexing. This value may be copied
from the <tt>ExcludedVolumeTypes</tt> parameter in the
<code>[LivelinkExtractor]</code> section of the opentext.ini file.

<em>Default Value:</em>
<pre><code>    &lt;property name="excludedVolumeTypes" value="148,161,162"/&gt;<br>
</code></pre>

<h4>excludedLocationNodes</h4>
Specifies the IDs of the nodes that you want to exclude from
indexing. Excluding a node means that it is not indexed, and
if it is a container, none of the items it contains are
indexed.

Excluding nodes requires the use of the DTreeAncestors table in
Livelink, which in turn requires that the Livelink Recommender
agent be enabled. The latest monthly Livelink patches are
recommended.

A comma-separated list of object IDs, optionally enclosed by
braces.

<em>Default Value:</em>
<pre><code>    &lt;property name="excludedLocationNodes" value=""/&gt;<br>
</code></pre>

<h4>includedExtendedData</h4>
A map of the ExtendedData attributes that are indexed and used
to construct the HTML content. Each subtype can have different
attributes indexed.

The map contains keys that consist of comma-separated subtype
integers. The special string "default" is not supported. These are
mapped to a comma-separate list of attribute names, which should
appear in the ExtendedData field of the given subtypes.

<em>Default Value:</em>
<pre><code>    &lt;property name="includedExtendedData"&gt;<br>
        &lt;map&gt;<br>
            &lt;entry key="130,134" value="Content" /&gt;<br>
            &lt;entry key="202" value="Mission,Goals,Objectives,Initiatives" /&gt;<br>
            &lt;entry key="206" value="Instructions,Comments" /&gt;<br>
            &lt;entry key="208" value="Headline,Story" /&gt;<br>
            &lt;entry key="218" value="Instruction,Questions" /&gt;<br>
        &lt;/map&gt;<br>
    &lt;/property&gt;<br>
</code></pre>

<h4>includedObjectInfo</h4>
The object info attributes that you want to index.

A comma-separated list of attribute names. For a list of
object info attributes, see "ObjectInfo Attributes" in the
<em>Livelink API Developer's Reference Guide</em> from Open Text.

<em>Default Value:</em>
<pre><code>    &lt;property name="includedObjectInfo" value="" /&gt;<br>
</code></pre>

<h4>includedVersionInfo</h4>
The version info attributes that you want to index.

A comma-separated list of attribute names. For a list of
version info attributes, see "VersionInfo Attributes" in the
<em>Livelink API Developer's Reference Guide</em> from Open Text.

<em>Default Value:</em>
<pre><code>    &lt;property name="includedVersionInfo" value="" /&gt;<br>
</code></pre>

<h4>includedCategories</h4>
The IDs of the categories that you want to index. Including a
category means that when that category is applied to an item, the
attributes are indexed as metadata for that item.

A comma-separated list of object IDs for categories, and/or one of
the following special strings:
<dl>
<dt><tt>all</tt>
<dd>All categories that are applied to the item are indexed.</dd>
<dt><tt>searchable</tt>
<dd>Only attributes that have the <b>Show in Search</b> parameter
enabled, from each of the categories that are applied to the item,
are indexed.  Otherwise, all attributes of the categories are indexed.</dd>
<dt><tt>name</tt>
<dd>The category name will be indexed as the value of a
"Category" property.</dd>
<dt><tt>none</tt>
<dd>No attributes from any of the categories that are applied to
the item are indexed. This value turns off the indexing of
categories.</dd>

Specifying an empty string is the same as "all".

<em>Default Value:</em>
<pre><code>    &lt;property name="includedCategories" value="all,searchable" /&gt;<br>
</code></pre>

<h4>excludedCategories</h4>
The IDs of the categories that you do not want to index.
Excluding a category means that when that category is applied to
an item, the attributes are <em>not</em> indexed as metadata
for that item.

A comma-separated list of object IDs for categories, or one of
the following special strings:
<dl>
<dt><tt>all</tt>
<dd>All attributes from each of the categories that are applied to
the item are excluded. This value turns off the indexing of
categories.</dd>
<dt><tt>none</tt>
<dd>No attributes from any of the categories that are applied to
the item are excluded. </dd>

Specifying an empty string is the same as "none".

<em>Default Value:</em>
<pre><code>    &lt;property name="excludedCategories" value="" /&gt;<br>
</code></pre>

<h4>includedSelectExpressions</h4>
The additional SQL <code>SELECT</code> expressions that you want to index.
The expressions are added to the main traversal query
against the WebNodes view and the resulting values are indexed
under the given property name. If the property exists, a new value
will be added to it.

A map from property names to SQL <code>SELECT</code> expressions.

This is similar to adding a property with a document filter, except
that the values here can be based on data from the database.
In the query, the WebNodes view is given a range variable, or
table correlation, of "<code>a</code>".
For example, to index a count of the siblings of each document,
you could include the following entry in the map:
<pre><code>    &lt;entry key="siblingCount"<br>
          value="(select count(*)-1 from DTree d where d.ParentID = a.ParentID)" /&gt;<br>
</code></pre>

<em>Default Value:</em>
<pre><code>    &lt;property name="includedSelectExpressions"&gt;<br>
      &lt;map&gt;&lt;/map&gt;<br>
    &lt;/property&gt;<br>
</code></pre>

<em>Since:</em> 2.8

<h4>showHiddenItems</h4>
Specifies whether hidden items, or their children, are shown
in the search results. This property is used for authorization,
and not for indexing.

Excluding hidden items, by setting this property to false,
requires the use of the DTreeAncestors table in Livelink, which in
turn requires that the Livelink Recommender agent be enabled. The
latest monthly Livelink patches are recommended. Setting
[useDTreeAncestors](#usedtreeancestors)
to <tt>false</tt> is not supported with this configuration.

One of the following values:
<dl>
<dt><tt>{}</tt> or <tt>false</tt>
<dd>Do not show hidden items.
<dt><tt>{'ALL'}</tt> or <tt>true</tt>
<dd>Show all hidden items.</dd>

This value may be copied from the <tt>ShowHiddenItems</tt>
parameter in the <code>[Explorer]</code> section or in the
<code>[Atlas]</code> section of the opentext.ini file.

Subtype numbers in the list are silently accepted, but ignored.

<em>Default Value:</em>
<pre><code>    &lt;property name="showHiddenItems" value="true" /&gt;<br>
</code></pre>

<h4>sqlWhereCondition</h4>
The additional SQL <code>WHERE</code> conditions that you want to use to restrict
the items to be indexed. The conditions are added to the main traversal query
against the WebNodes view and may reference any searchable columns in that
view. In the query, the WebNodes view is given a range variable, or
table correlation, of "<code>a</code>".

A SQL predicate.

<em>Default Value:</em>
<pre><code>    &lt;property name="sqlWhereCondition" value="" /&gt;<br>
</code></pre>

<em>Since:</em> 2.8.4

<h4>pushAcls</h4>
Specifies whether ACLs and group memberships are sent to the GSA for secure items. ACLs are part of the indexed documents. Group memberships are fed separately to the GSA, and the schedule for group feeds is controlled by the [groupFeedSchedule](#groupfeedschedule) property.

One of the following values:
<dl>
<dt><tt>false</tt>
<dd>Do not send ACLs and group memberships. Secure items require late binding authZ.
<dt><tt>true</tt>
<dd>Send ACLs and group memberships. Secure items use early binding.</dd>

<em>Default Value:</em>
<pre><code>    &lt;property name="pushAcls" value="true" /&gt;<br>
</code></pre>

<em>Since:</em> 3.4

<h4>groupFeedSchedule</h4>
Specifies a cron schedule for group membership feeds. The [pushAcls](pushacls) property must be set to `true` for group feeds to be sent.

The schedule value uses the cron format `minute hour dayOfMonth month dayOfWeek`. For example, the default value of `0 0 * * *` feeds groups daily at midnight.

<em>Default Value:</em>
<pre><code>    &lt;property name="groupFeedSchedule" value="0 0 * * *" /&gt;<br>
</code></pre>

<em>Since:</em> 3.4

<h4>trackDeletedItems</h4>
Specifies whether to track items that have been deleted from
the Livelink repository, so that those items may also be deleted
from the Google search index.

For optimal performance tracking deleted items, the <tt>useIndexedDeleteQuery</tt>
property should be set to <tt>true</tt>. This property was added in version 3.4.
With earlier versions of the connector, the Livelink
system administrator should add a database index for the AuditID,
AuditDate, and EventID columns of the DAuditNew table of the
Livelink backend database.

Deleting documents from a connector instance that only indexes
a small portion of the repository is inefficient. To reasonably
manage GSA licensing limits, you might consider disabling GSA
deletes for those instances, while leaving them enabled for a
connector instance that indexes the entire repository.

One of the following values:
<dl>
<dt><tt>false</tt>
<dd>Do not track deleted items.
<dt><tt>true</tt>
<dd>Track deleted items, sending delete notifications to the
Google Search Appliance.</dd>

<em>Default Value:</em>
<pre><code>    &lt;property name="trackDeletedItems" value="true" /&gt;<br>
</code></pre>

<h4>useIndexedDeleteQuery</h4>

Specifies that the connector should use a query optimized for the default indexes of Livelink when checking for deletes.

To use this optimization with Oracle, a view needs to be added to the white list. See the [Release Notes](https://raw.githubusercontent.com/googlegsa/livelink.v3/master/RELEASE_NOTES) for details about the white list.

<pre><code>    (select b.*,<br>
         TO_CHAR(AuditDate, 'YYYY-MM-DD HH24:MI:SS') as GoogleAuditDate<br>
     from DAuditNew b)<br>
</code></pre>

For optimal performance tracking deleted items when this property is <tt>false</tt>, which is the default value, the Livelink system administrator should add a database index for the AuditID, AuditDate, and EventID columns of the DAuditNew table of the Livelink backend database.

One of the following values:
<dl>
<dt><tt>false</tt>
<dd>Use the legacy query, which requires a custom index for optimal performance.
<dt><tt>true</tt>
<dd>Use an improved query, which uses the default indexes.</dd>

<em>Default Value:</em>
<pre><code>    &lt;property name="useIndexedDeleteQuery" value="false" /&gt;<br>
</code></pre>

<em>Since:</em> 3.4

<h4>displayPatterns</h4>
A map of the relative display URLs used in search results.
Each subtype can have a different relative URL. This URL suffix is
combined with the value of the displayUrl property to form a
complete URL for each item in the search results.

The map contains keys that consist of comma-separated subtype
integers, or the special string "default". These are mapped to a
<tt>java.text.MessageFormat</tt> pattern. There are four
parameters that can be used in each pattern, delimited by braces:
<dl>
<dt> 0
<dd> The object ID.</dd>
<dt> 1
<dd> The volume ID.</dd>
<dt> 2
<dd> The subtype.</dd>
<dt> 3
<dd> The display action, which varies by subtype and is configured
by the displayActions property.</dd>
<dt> 4
<dd> The filename with extension, based on the name of the item
and the version filename extension. Intended for use
with <tt>doc.Fetch</tt> URLs (see the example below).</dd>

To fetch documents directly from the search results, instead of
linking to the Overview or Properties page, add one of the following
entries to the map:
<pre><code>    &lt;entry key="144" value="/open/{0}" /&gt;<br>
</code></pre>
or
<pre><code>    &lt;entry key="144" value="/{0}/{4}?func=doc.Fetch&amp;amp;nodeid={0}&amp;amp;viewType=1" /&gt;<br>
</code></pre>

<em>Default Value:</em>
<pre><code>    &lt;property name="displayPatterns"&gt;<br>
        &lt;map&gt;<br>
            &lt;entry key="141" value="?func=llworkspace" /&gt;<br>
            &lt;entry key="142"<br>
                   value="?func=ll&amp;amp;objtype=142&amp;amp;objAction=browse" /&gt;<br>
            &lt;entry key="default"<br>
                   value="?func=ll&amp;amp;objId={0}&amp;amp;objAction={3}" /&gt;<br>
        &lt;/map&gt;<br>
    &lt;/property&gt;<br>
</code></pre>

<h4>displayActions</h4>
A map of the display actions used in search results.
Each subtype can have a different action.

The map contains keys that consist of comma-separated subtype
integers, or the special string "default". These are mapped to
Livelink action names, such as "browse" or "overview". If the map
contains an entry mapping "144" (documents) to "overview", and the
Livelink server is version 9.5 or earlier, the "properties"
action is used instead.

<em>Default Value:</em>
<pre><code>    &lt;property name="displayActions"&gt;<br>
        &lt;map&gt;<br>
            &lt;entry key="0,136,202,402" value="browse" /&gt;<br>
            &lt;entry key="1" value="open" /&gt;<br>
            &lt;entry key="130,134,215" value="view" /&gt;<br>
            &lt;entry key="144" value="overview" /&gt;<br>
            &lt;entry key="204" value="BrowseTaskList" /&gt;<br>
            &lt;entry key="206" value="BrowseTask" /&gt;<br>
            &lt;entry key="207" value="ViewChannel" /&gt;<br>
            &lt;entry key="208" value="ViewNews" /&gt;<br>
            &lt;entry key="218" value="OpenPoll" /&gt;<br>
            &lt;entry key="default" value="properties" /&gt;<br>
        &lt;/map&gt;<br>
    &lt;/property&gt;<br>
</code></pre>

<h4>useDTreeAncestors</h4>
Specifies whether to use the DTreeAncestors table to get hierarchy
information. Using the database table is faster, but the table may be
empty or incomplete.

Due to performance issues, Open Text has sometimes recommended turning off the
Recommender agent. There have also been a number of bugs that led to missing entries. Many
of the performance issues and other bugs have been fixed in the latest monthly patches, but it
would be nice not to rely on DTreeAncestors since many deployments have incomplete or missing
data.

If the use of DTreeAncestors is disabled, then a [Genealogist](#genealogist)
implementation class will be used to get hierarchy information.

One of the following values:
<dl>
<dt><tt>false</tt>
<dd>Use multiple, separate database queries to get information about the hierarchy.
<dt><tt>true</tt>
<dd>Use the DTreeAncestors table.</dd>

<em>Default Value:</em>
<pre><code>    &lt;property name="useDTreeAncestors" value="true" /&gt;<br>
</code></pre>

<em>Since:</em> 2.6.10

<h4>useDTreeAncestorsFirst</h4>

Specifies whether to perform a join with DTreeAncestors to get hierarchy information. The join may be faster or slower than getting the hierarchy information separately. It is most beneficial when only a small portion of a large repository is being indexed.

You must also set the [useDTreeAncestors](#usedtreeancestors) property to `true` (the default) to use this optimization. It is not compatible with the genealogists.

To use this optimization with Oracle, a view needs to be added to the white list. See the [Release Notes](https://raw.githubusercontent.com/googlegsa/livelink.v3/master/RELEASE_NOTES) for details about the white list.

<pre><code>    (select * from DTree join DTreeAncestors using (DataID)<br>
        order by ModifyDate, DataID)<br>
</code></pre>

One of the following values:
<dl>
<dt><tt>false</tt>
<dd>Use one or more separate database queries to get information about the hierarchy.
<dt><tt>true</tt>
<dd>Use a join with the DTreeAncestors table.</dd>

<em>Default Value:</em>
<pre><code>    &lt;property name="useDTreeAncestorsFirst" value="false" /&gt;<br>
</code></pre>

<em>Since:</em> 3.4

<h3>Other Properties</h3>

<h4>authenticationManager</h4>
The <tt>AuthenticationManager</tt> instance to use
when authenticating before providing access to content.

There are three <tt>AuthenticationManager</tt> implementations in the
<tt>com.google.enterprise.connector.otex</tt> package:
<dl>
<dt><tt>LivelinkAuthenticationManager</tt>
<dd>This implementation authenticates by using the
provided credentials to log in to Livelink.
<dt><tt>NoOpAuthenticationManager</tt>
<dd><b>Note: This value bypasses Livelink security.</b>
This implementation authenticates all users. An
optional "sharedPassword" property may be
configured containing a password which must be
present in the credentials.
<dt><tt>LdapAuthenticationManager</tt>
<dd>This implementation uses the provided credentials
to authenticate against an LDAP server. Two
properties are required:
<dl>
<dt><tt>providerUrl</tt>
<dd>The LDAP or LDAPS URL for the directory server.
<dt><tt>securityPrincipalPattern</tt>
<dd>The DN to use for authentication. A single
<tt>java.text.MessageFormat</tt>
parameter should be supplied;<br>
the provided username will be substituted
there. For example:
<pre>uid={0},ou=people,dc=example,dc=com</pre></dd></dd>

<em>Default Value:</em>
<pre><code>    &lt;property name="authenticationManager"&gt;<br>
        &lt;bean class="com.google.enterprise.connector.otex.LivelinkAuthenticationManager"/&gt;<br>
    &lt;/property&gt;<br>
</code></pre>

In versions prior to 2.6.10, a custom authentication manager was assigned by editing
the <tt>authenticationManager</tt> bean definition in connectorInstance.xml.

<h4>authorizationManager</h4>
The <tt>AuthorizationManager</tt> instance to use
when authoring specific documents for specific users.

There is a single <tt>AuthorizationManager</tt> in the connector,
but custom implementations can be used.

<em>Default Value:</em>
<pre><code>    &lt;property name="authorizationManager"&gt;<br>
        &lt;bean class="com.google.enterprise.connector.otex.LivelinkAuthorizationManager"/&gt;<br>
    &lt;/property&gt;<br>
</code></pre>

<em>Since:</em> 2.6.10

<h4>publicContentAuthorizationManager</h4>
The <tt>AuthorizationManager</tt> instance to use
when assigning public access to documents that are accessible
by the [publicContentUsername](#publiccontentusername) user.
Unlike the [authorizationManager](#authorizationmanager), this
bean must be an instance of <tt>LivelinkAuthorizationManager</tt>.

There is a single <tt>AuthorizationManager</tt> in the connector,
but custom implementations can be used.

<em>Default Value:</em>
<pre><code>    &lt;property name="publicContentAuthorizationManager"&gt;<br>
        &lt;bean class="com.google.enterprise.connector.otex.LivelinkAuthorizationManager"/&gt;<br>
    &lt;/property&gt;<br>
</code></pre>

<em>Since:</em> 2.6.10

<h4>tryLowercaseUsernames</h4>
A hack to try using a lowercase version of the supplied
username for authorizations. If <tt>true</tt>, the lowercase
form of the username will be tried first, and if authorization
fails, the original form of the username will be tried.
If <tt>false</tt>, only the original form of the username will
be tried.

<em>Default Value:</em>
<pre><code>    &lt;property name="tryLowercaseUsernames" value="false"/&gt;<br>
</code></pre>

<h4>contentHandler</h4>
The name of the <tt>ContentHandler</tt> implementation
class to use when retrieving document content for indexing.

There are four <tt>ContentHandler</tt> implementations in the
<tt>com.google.enterprise.connector.otex</tt> package:
<dl>
<dt><tt>ByteArrayContentHandler</tt>
<dd> The fastest implementation, but not a very scalable one
because it maintains the entire content in a byte array.
<dt><tt>FileContentHandler</tt>
<dd> Stores the content in a temporary file, but performs very
badly for files larger than 10 MB.
<dt><tt>HttpURLContentHandler</tt>
<dd> Retrieves the content directly from the Livelink server using
an <tt>HttpURLConnection</tt>. Performance is inexplicably
disappointing, in line with but consistently 1-1/2 to 3 times slower
than the others.
<dt><tt>PipedContentHandler</tt>
<dd> <b>DO NOT USE:</b> This implementation has several bugs that
prevent its use, including a potential for deadlock and failures in
exception handling that can lead to infinite loops during traversal.</dd>

Starting in version 2.8.4, the property value can also be a bean,
in addition to the class name strings. The <tt>HttpURLContentHandler</tt>
supports properties of its own:
<dl>
<dt><tt>urlBase</tt>
<dd> The URL prefix used to retrieve the document. The default value is
the value of the <b>Livelink URL</b> field in the connector configuration page.
<dt><tt>urlPath</tt>
<dd> The URL path used to retrieve the document. The default value is
<code>"?func=ll&amp;objAction=download&amp;objId="</code>.
<dt><tt>connectTimeout</tt>
<dd> The connect timeout in seconds. The default timeout is zero, which
means timeouts are disabled. <em>Since:</em> 3.2.2
<dt><tt>readTimeout</tt>
<dd> The read timeout in seconds. The default timeout is zero, which
means timeouts are disabled. <em>Since:</em> 3.2.2

For example:
<pre><code>    &lt;property name="contentHandler"&gt;<br>
        &lt;bean class="com.google.enterprise.connector.otex.HttpURLContentHandler"&gt;<br>
            &lt;property name="urlPath" value="?func=myfunc&amp;objid="/&gt;<br>
            &lt;property name="readTimeout" value="60"/&gt;<br>
        &lt;/bean&gt;<br>
    &lt;/property&gt;<br>
</code></pre>

<em>Default Value:</em>
<pre><code>    &lt;property name="contentHandler"<br>
              value="com.google.enterprise.connector.otex.FileContentHandler"/&gt;<br>
</code></pre>

<h4>servtype</h4>
The database server type.

Valid values begin with "MSSQL" or "Oracle". Sybase is not
supported. This value may be copied from the <tt>servtype</tt>
parameter in the
<code>[dbconnection:</code><em>connection_name</em><code>]</code> section of
the opentext.ini file. If the value is empty the database type will
be determined automatically.

<em>Default Value:</em>
<pre><code>    &lt;property name="servtype" value=""/&gt;<br>
</code></pre>

<h4>genealogist</h4>
The name of the <tt>Genealogist</tt> implementation
class to use to lookup folder hierarchy information when
[useDTreeAncestors](#usedtreeancestors) is <tt>false</tt>.

There are three <tt>Genealogist</tt> implementations in the
<tt>com.google.enterprise.connector.otex</tt> package:
<dl>
<dt><tt>Genealogist</tt>
<dd> The basic implementation, which uses one query for each item in a batch for each
level of the hierarchy.
<dt><tt>HybridGenealogist</tt>
<dd> Uses a single query to get the parents of all items in a batch, and then
uses one query for each item for each additional level of the hierarchy.
<dt><tt>BatchGenealogist</tt>
<dd> Uses one query for each level of the hierarchy.

<em>Default Value:</em>
<pre><code>    &lt;property name="genealogist"<br>
              value="com.google.enterprise.connector.otex.BatchGenealogist"/&gt;<br>
</code></pre>

<em>Since:</em> 2.6.10