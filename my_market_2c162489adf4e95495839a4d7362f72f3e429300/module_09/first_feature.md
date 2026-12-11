# 🥇 My first feature

The first slice of my backlog's most valuable feature: listings, offered or asked for, that anyone can take.

## 📋 My listings

```csv
id,side,what,description,when,price,unit,by,taken_by
m1,offer,Workout slot,Reserve a 40 minute workout window,Mon 22:00,3,dollars,Alex,
m2,request,Workout slot,Need a 40 minute slot for my night shift workout,Mon 22:00,5,dollars,Sam,
m3,offer,AI workout recommendation,Get a personalized 40 min plan based on energy level,Any,1,knowledge,Jordan,
m4,request,AI workout recommendation,Want AI to suggest a swim routine for my break,Thu 02:00,2,knowledge,Taylor,
m5,offer,Break reminder,Send me a push reminder before each break,Daily,0,minutes,Riley,
m6,offer,Energy buddy,Partner to match my energy level for a quick run,Fri 01:00,2,energy,Morgan,
```
{: .dataset #listing }

[My listings](#)
{: .datagrid source="listing" #my_list columns="what, side, when, price, unit, by, taken_by" height="230" }

[One listing](#)
{: .form master="my_list" #one_listing editable="true" title="📝 One listing — pick it in the list" }

## 🧪 My proof

```gherkin
Feature: My first feature
  Scenario: I display the list
    When I display the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    :::
    Then I see its listings
    :::python
    assert self.list.row_count > 0, "your list is empty — ask Bill for your listings, page 2"
    :::

  Scenario: I take one
    Given an open listing, picked in the list
    :::python
    self.list = getattr(self.page, "my_list", None)
    assert self.list, "no list yet — page 2 brings it"
    takers: list = [str(t or "").strip() for t in self.list.source.values("taken_by")]
    assert takers, "your list is empty — ask Bill for your listings, page 2"
    assert "" in takers, "every listing is taken already"
    self.list.select(takers.index("") + 1)
    :::
    When I take it
    :::python
    take = getattr(self.page, "take", None)
    assert take, "no 🤝 Take it button yet — page 3"
    take.click()
    :::
    Then it is taken
    :::python
    assert str(self.list.row.taken_by or "").strip(), "the listing is still open — your button wrote no name (signed in?)"
    :::
```
{: .feature #feature_01 visible="true" status="pending" }

[🤝 Take it](#)
{: .button #take }
```python
listing = button.page.my_list.row
if not listing.taken_by:
    listing.taken_by = button.me()
```
{: .onclick }