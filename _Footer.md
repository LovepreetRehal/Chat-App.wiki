        try {
            // Check if the date header should be shown
            val timestamp: Long = convertToTimestamp(mMessageList[i].created_at)
            if (i == 0 || !isSameDay(timestamp, convertToTimestamp(mMessageList[i - 1].created_at))) {
                holder.dateTextView.visibility = View.VISIBLE
                holder.dateTextView.text = formatDate(timestamp)
            } else {
                holder.dateTextView.visibility = View.GONE
            }
        }catch (e:Exception){
            Log.e("DatingCHAT", "onBindViewHolder: "+e.message)
        }


  fun convertToTimestamp(dateString: String): Long {
        val sdf = SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss.SSSSSS'Z'", Locale.getDefault())
        sdf.timeZone = TimeZone.getTimeZone("UTC")
        val date = sdf.parse(dateString)
        return date?.time ?: 0L
    }


    // Utility function to check if two timestamps are on the same day
    private fun isSameDay(timestamp1: Long, timestamp2: Long): Boolean {
        val sdf = SimpleDateFormat("yyyyMMdd", Locale.getDefault())
        return sdf.format(Date(timestamp1)) == sdf.format(Date(timestamp2))
    }

    // Utility function to format the timestamp into a readable date string
    private fun formatDate(timestamp: Long): String {
        val sdf = SimpleDateFormat("MM/dd/yyyy", Locale.getDefault())
        return sdf.format(Date(timestamp))
    }


 this is for chat date 