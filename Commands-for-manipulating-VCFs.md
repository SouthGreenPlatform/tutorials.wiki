**************************
**Author(s)**: Christine Tranchant

**Date**: 06/03/2017

**Keywords**: 

**Description**: 
**********

## Summary

<!-- TOC depthFrom:2 depthTo:2 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Example](#example)
- [User account](#user-account)


<!-- /TOC -->


## Example
|  TAG NAME |  TAG VALUE |
|---|---|
|  &lt;GR&gt; | mg  |

## User account

Only for sudoers

    ssh -Y <SUDOER_NAME>@fagne.cirad.fr
    sudo useradd <USER_NAME>
    sudo passwd <USER_NAME>

To add a user on a specific group see below (e.g. wheel, `<GROUP_NAME>`, www-`<GROUP_NAME>`)

The wheel group is a special user group used on some Unix systems to control access to the sudo command, which allows a user to masquerade as another user (usually the super user).
