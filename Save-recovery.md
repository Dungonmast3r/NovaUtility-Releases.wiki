# Save recovery

From version 0.6.6, settings and optimization/debloat undo records are written to a temporary replacement before the saved file is replaced. A previous valid file is retained as a recovery copy. If a main file is missing or contains malformed JSON, loading can fall back to that copy.

Recovery requires an available valid copy and may restore the previous saved state. It is not a replacement for a Windows backup. Avoid manually deleting or editing undo records you may need later.

[Back to Home](Home)
