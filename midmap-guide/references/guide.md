# How to use Midmap

This board was created by the `midmap-guide` skill to introduce Midmap and help you learn how to use boards, nodes, agent collaboration, version control, and Markdown.

## Board

A board is a canvas where you and your agent organize information around topics.

Use the sidebar to manage your boards:

- **Create a board**: Start a new board or import one from a Markdown file.
- **Switch boards**: Select a board from the board list.
- **Delete a board**: Remove a board you no longer need.

Click the board name at the top to view its details.

### Nodes

A node represents a topic or item on a board; parent and child nodes show how ideas relate.

Click a node to select it, then click the part you want to edit. Hover over the node and open **More** for additional actions, such as:

- Add or edit a description, link, or image.
- Add a to-do or mark.
- Add a child or sibling node.
- Move, copy, cut, paste, or delete nodes.

Drag a node to move it within the board, changing its position or parent to reorganize the hierarchy.

### Layout and zooming

Choose a layout from the canvas toolbar to view your board in different ways:

- **Vertical layout**: Arranges nodes vertically by hierarchy and collapses all node content by default. Useful for quickly browsing the node hierarchy.
- **Document layout**: Arranges nodes vertically. Useful for browsing and reading content from top to bottom.
- **Horizontal layout**: Arranges first-level child nodes horizontally. Useful for viewing the content of multiple nodes at once.

When switching layouts, click to select a node beforehand; it will remain visible after the switch.

You can drag the board to move around and choose from three zoom levels. The zoom controls are in the toolbar at the top.

## Work with an agent

Work with your agent to create boards, organize nodes, and respond to comments.

- **Boards**: Ask your agent to create a board, find an existing board, or delete a board you specify.
- **Nodes**: Ask your agent to find, add, update, or remove nodes. Describe the topic and the changes you want in your request.
- **Comments**: Ask your agent to read new comments on the current board and respond to them. By default, a comment is shown to the agent only once. To see comments that have already been read, open the **Comment panel** and select **View read**.

For example, create a board:

```text
Create a board for planning my next trip.
```

Organize information in the current board:

```text
Add a packing list under the Travel preparation node.
```

Read comments on the current board:

```text
Read the new comments on this board and respond to them.
```

### Comments for a node

Hover over a node to add a **comment** associated with it. Choose the type that matches your intent:

- **Command**: Ask your agent to perform an action on the node.
- **Discuss**: Raise a question or topic for your agent to discuss with you.

Comments are not automatically pushed to your agent. You can add several comments, then ask your agent in conversation to read and handle them together.

For example, add a **Command** to this node:

```text
Change title: Comments for a node -> Leave Feedback
```

Then ask your agent in its conversation interface:

```text
Read the comments and execute the commands.
```

Open the **Comment panel** in the upper-right corner to view comments you have added.

### Comment panel

Open the **Comment panel** in the upper-right corner of the board to view and manage comments:

- **View comments**: Review unread comments associated with nodes on the current board.
- **View read comments**: Select **View read** to include comments already read by an agent; select **Hide read** to hide them again.
- **Mark as unread**: Mark a read comment as unread so it can be presented to an agent again.
- **Edit or delete**: Update or remove individual comments; use **Clear read** to clear read comments.

## See what your agent did

Midmap records each agent change in a change record. Use **Undo** and **Redo** on the board to move backward or forward through changes.

For each round of agent updates, Midmap can highlight nodes to show:

- **Added nodes**: Nodes created in the round.
- **Updated nodes**: Nodes whose content was changed.
- **Deleted nodes**: The location of nodes removed from the board.
- **Changed child nodes**: A parent node whose children have changed.

> If you undo changes and then edit the board, the undone changes ahead of the current point will be removed from the history and cannot be redone. Review them before making a new edit.

### Activity panel

Open the **Activity panel** at the lower left of the board to review agent activity and change history:

- **Open or close the panel**: Use the button at the lower left to show or hide change records and node highlights on the board.
- **Show latest or show all**: When the panel is open, switch between recent changes and the full change history.
- **Preview a change**: Hover over a change record to highlight the corresponding nodes on the board.
- **Undo and redo**: Use **Undo** and **Redo** to move through changes in order.

### Node history

Hover over a node and select **History** to view its previous versions. Select a version and use **Compare** to see the differences between it and the current version, including highlighted additions and removals.

Select **Restore** to apply a previous version's content to the current node. This creates a new update rather than removing the existing versions, so you can restore versions more than once.

Node history follows an individual node and records changes made by you or an agent. The change record in the **Activity panel** shows changes across the board, grouped by activity. For agent changes, the recorded reason helps explain why the change was made.

> If the board is in an undone state, restoring a node creates a new update and may clear subsequent redo history.

## Support for Markdown

Move information between Midmap and Markdown files or other applications:

- **Import**: Choose **Import from Markdown** in the sidebar to create a board from a Markdown file. Its headings and content become the board's structure and information.
- **Export**: Export a board as a Markdown file from its board details. For a board imported from Markdown, you can also choose to overwrite the original file.
- **Copy**: Copy a node to the clipboard and paste it into a text editor as Markdown. Its child nodes are included in the copied structure.
- **Paste**: Select a node and paste Markdown text to bring its content into the board. Headings or lists can be used to organize the pasted content into nodes.

## Learn more

Find more ways to use and customize Midmap:

- **Settings**: Open **Settings** from the sidebar to adjust Midmap.
- **Help**: Open **Help** from the sidebar to find the user guide, send feedback, or get in touch.
- **Sidebar**: Collapse the sidebar to make more room for the canvas, or expand it again when needed.
- **Documentation**: Explore the [English documentation](https://midmap.app/docs) or [Chinese documentation](https://midmap.app/cn/docs) for more features and guidance.