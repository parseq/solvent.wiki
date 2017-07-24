Another Concentrate's key feature is track filtration. It allows you to filter track's objects using _queries_ of any complexity. By query we mean an expression consisting of conditions imposed on track's attributes (e.g. `QUAL > 5`) combined using logical contexts (`AND`, `OR`, `XOR`).

# Conditions

Every track has its own set of attributes, i.e. set of properties every track's object might have. Concentrate represents metadata of a particular data source as an attribute of one of this types:

|Type|Description|Values|Multivalued|Available operators*|
|----|-----------|------|-----------|--------------------|
|**String**|Represents any string property|_any string value_|`false`|`=`, `!=`, `~`, `~*`|
|**Integer**|Represents any property of integer values|_any integer value_|`false`|`=`, `!=`, `>`, `>=`, `<`, `<=`|
|**Float**|Represents any property of floating point values|_any floating point value_|`false`|`=`, `!=`, `>`, `>=`, `<`, `<=`|
|**Set**|Represents property, which can be described by some enumeration (can be any of described above in case of property has few distinct values inside the data source)|_any values from the enumeration_|`true`|`\|`|
|**Boolean**|Represetns "flag" property or property of boolean values|`true`, `false`|`false`|`=`, `!=`|

\* — see table below for operators description

|Operator|Name|Description|
|--------|----|-----------|
|`=`|**EQUALS**|Equals binary operator|
|`!=`|**NOT EQUALS**|Negation of `=` operator|
|`>`|**GREATER**|Greater binary operator|
|`>=`|**GRETER OR EQUALS**|Same as `OR`-composition of `=` and `>` operators|
|`<`|**LESS**|Negation of `>=` operator|
|`<=`|**LESS OR EQUALS**|Negation of `>` operator|
|`~`|**LIKE**|Roughly speaking, using to determine whether left operand contains right as a subunit|
|`~*`|**ILIKE**|Case insensitive `~` operator|
|`\|`|**IN**|Using to determine whether left operand has values inside right|

Here are some condition examples:

|Condition|Explanation|
|---------|-----------|
|`QUAL > 5.5`|Tells Concentrate to show only those track's objects, which have `QUAL` floating point property greater than `5.5`|
|`name ~ chr2`|In case of human genome chromosome's track Concentrate would only show chromoromes **chr2**, **chr20**, **chr21**, **chr22**|
|`genotype \| [0/0, 1/1]`|If we use VCF data source, this will tell Concentrate to show only homozygous variants (homozygous wild type and homozygous with first alternate allele to be precise)|

# Logical contexts

By default all conditions are put into `AND` logical context. That means, that all its conditions should be applied to every data source's object, and object would be shown if and only if its properties satisfy _all_ present conditions. Concentrate operates with three logical contexts:

|Logical context|Track's object should be shown if it                     |
|---------------|---------------------------------------------------------|
|`AND`          |satisfies **_all_** present in the context conditions    |
|`OR`           |satisfies **_any_** of present in the context condition  |
|`XOR`          |satisfies **_only one_** present in the context condition|

Every logical context can be used in query expression as a condition inside another logical context, so you can combine them with another conditions using the same logical operators.

# UI

To filter target track use filter button on the right of target track.

Track filtration UI view:

![filters](https://gist.githubusercontent.com/amafanasyev/460ea5042851b64672d2368823ca01d2/raw/95aa52f4c52f4559b2284926f5b05845cd6b8892/filtration.png)

## Add new attribute filter

To add new attribute filter (condition) to the expression:
1. select target attribute from track's available attributes;
2. configure it (select operator, specify its value);
3. click on the _build button_ (**Click here to build the filter**);
4. click on the target logical context (or **Empty filter** UI element).

## Switch logical context

To switch target logical context to another type:
1. open logical context's context menu (right click on any target's context logical operator);
2. move to **Switch context** submenu;
3. select logical context type to switch target to.

## Create new logical context

To create new logical context inside existing one:
1. open target attribute filter's (existing one, which will populate new logical context inside the current) context menu (right click on the target attribute filter);
2. move to **Put into context** submenu;
3. select logical context type to create (target attribute filter would be put into it and replaced by it inside current context).

## Extra

Context menus also have several options:
* **Remove** – it will remove target attribute filter or logical context (with all its content);
* **Unfold** – it will unfold target logical context, i.e. remove it and put all its elements into parent logical context.

After the expression would be ready, you can apply filter by just clicking the **Apply** button.