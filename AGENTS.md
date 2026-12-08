# MageSuite_ProductDetailsReorder

## Overview

- Module: `MageSuite_ProductDetailsReorder`
- Namespace: `MageSuite\ProductDetailsReorder`
- Package: `creativestyle/magesuite-product-details-reorder`
- GitLab repo: `magesuite/product-details-reorder`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Framework` (layout structure, view config); `module.xml` sequences it, although it is not a module

## Summary

Lets the product detail page tabs and sections be ordered by a `sort_order` block argument in layout XML. It sorts the children of a layout group for the containers listed in the `sortable_containers` view variable (by default `product.info.details` and `product.info.details.main`), which theme-creativeshop uses to order the PDP detail sections.

## Features

### 1. Sort order for PDP detail groups (P2G-330)

- Why: the order of the blocks inside the PDP description/details area should be changeable from layout XML
- Entry: `Plugin/Framework/Data/Structure/ReorderDetailPageSections.php`, `aroundGetGroupChildNames` on `Magento\Framework\Data\Structure`, `etc/di.xml` (global), no sortOrder
- Config: `etc/view.xml`, vars of module `MageSuite_ProductDetailsReorder`, `sortable_containers` = `product.info.details`, `product.info.details.main`; a theme can extend the list in its own `view.xml`
- Logic:
  - only for parents listed in `sortable_containers`; every other `getGroupChildNames()` call passes through
  - reads `sort_order` of each child block (`$block->getSortOrder()`); a block without it counts as `10`
  - sorts only when at least one child has a `sort_order`; otherwise the layout order stays
- Gotchas:
  - theme-creativeshop sets `sort_order` arguments in `Magento_Catalog/layout/catalog_product_view.xml` and moves blocks into `product.info.details.main`; layout `before`/`after` has no effect there once one child has a `sort_order`
  - only blocks are collected (`Layout::getChildBlocks()`): a container in the group disappears from the result when sorting applies
  - the plugin runs on every `Structure::getGroupChildNames()` call in all areas, and loads the view config each time

## Tests

- None
