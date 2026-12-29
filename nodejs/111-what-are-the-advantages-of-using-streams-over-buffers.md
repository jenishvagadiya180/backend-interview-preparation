# 111. What are the advantages of using streams over buffers?

Streams process data incrementally, so applications do not have to allocate memory for an entire large dataset before processing or sending it. This improves memory efficiency, allows earlier delivery of data and supports many concurrent large-file operations when appropriately limited. Streams can apply transformations such as compression while transferring data and manage backpressure between sources and destinations. A Buffer remains useful for a small complete binary payload or individual stream chunks. Streams are not automatically faster for every workload, but they are particularly beneficial for video downloads, large exports, continuous network data and file transfers.

## Example

Example: send a 2 GB video through a read stream instead of creating a 2 GB in-memory Buffer.
