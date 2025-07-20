```
(defun org-table-highlight-zebra-highlight ()
  (interactive)
  (let ((org-table-highlight-color-palette '("#FFE4B5" "#C1FFC1")))
     (goto-char (org-table-begin))
     (while (< (point) (org-table-end))
        (org-table-highlight-row)
        (forward-line 1))))
```
[1] https://www.reddit.com/r/emacs/comments/1lgpigu/new_package_orgtablehighlighthighlight_org_table/