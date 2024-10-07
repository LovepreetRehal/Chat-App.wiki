package com.app.casino.views.activity

import android.Manifest
import android.app.Activity
import android.app.Dialog
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.database.Cursor
import android.graphics.Bitmap
import android.graphics.drawable.Drawable
import android.net.Uri
import android.os.Build
import android.os.Bundle
import android.provider.MediaStore
import android.provider.OpenableColumns
import android.util.Log
import android.view.View
import android.view.ViewGroup
import android.view.Window
import android.widget.RatingBar
import android.widget.Toast
import androidx.activity.result.PickVisualMediaRequest
import androidx.activity.result.contract.ActivityResultContracts
import androidx.annotation.Nullable
import androidx.annotation.RequiresApi
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat
import androidx.lifecycle.ViewModelProvider
import androidx.recyclerview.widget.LinearLayoutManager
import com.app.casino.R
import com.app.casino.adapter.SelectedImagesAdapter
import com.app.casino.databinding.ActivityAddReviewBinding
import com.app.casino.databinding.MediaDialogBinding
import com.app.casino.retrofit.BaseResponse
import com.app.casino.utils.CommonMethods
import com.app.casino.viewModel.AddReviewsViewModel
import com.app.casino.views.activity.dating.EditDatingPhotoActivity
import com.app.casino.views.bottomsheet.CasinoListBottomSheet
import com.bumptech.glide.Glide
import com.bumptech.glide.load.engine.DiskCacheStrategy
import com.bumptech.glide.request.target.CustomTarget
import com.bumptech.glide.request.transition.Transition
import okhttp3.MediaType.Companion.toMediaTypeOrNull
import okhttp3.MultipartBody
import okhttp3.RequestBody.Companion.asRequestBody
import java.io.File
import java.io.InputStream

class AddReviewActivity : AppCompatActivity(), CasinoListBottomSheet.CategoryClickListener {

    lateinit var binding: ActivityAddReviewBinding
    var type: String = "image"
    var imageFile: File? = null
    private var selectedImages: MutableList<Uri> = mutableListOf()
    private var imageFiles: MutableList<File> = mutableListOf()

    var REQUEST_IMAGE_CAPTURE = 22
    var casinoID = ""
    var MY_PERMISSIONS_REQUEST_WRITE_EXTERNAL_STORAGE = 11
    var uploadImage: MultipartBody.Part? = null
    private val REQUEST_CAPTURE = 1

    lateinit var addReviewsViewModel: AddReviewsViewModel
    var user_id = "1"
    private lateinit var selectedImagesAdapter: SelectedImagesAdapter


    @RequiresApi(Build.VERSION_CODES.TIRAMISU)
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityAddReviewBinding.inflate(layoutInflater)
        setContentView(binding.root)
        initViews()
        val ratingBar = findViewById<RatingBar>(R.id.ratingBar)
        val params = ratingBar.layoutParams as ViewGroup.MarginLayoutParams
        params.marginStart = resources.getDimensionPixelSize(R.dimen.left_margin)
        params.marginEnd = resources.getDimensionPixelSize(R.dimen.right_margin)
        ratingBar.layoutParams = params

        initViewss()
        binding.btnAttach.setOnClickListener {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
                showImageDialog()
            } else {
                showImageDialog()

            }

        }

        binding.imgBack.setOnClickListener {
            finish()
        }

        binding.etCasinoName.setOnClickListener {
            val bottomSheetFragment = CasinoListBottomSheet()
            bottomSheetFragment.setCategoryClickListener(this)
            bottomSheetFragment.show(supportFragmentManager, bottomSheetFragment.tag)
        }


        binding.btnSubmit.setOnClickListener{
            if (binding.etReview.text.trim().isEmpty()) {
                binding.tvTitleError.visibility = View.VISIBLE
//                Toast.makeText(this, "Please enter title", Toast.LENGTH_SHORT).show()
            }
            else if (binding.etComment.text.trim().isEmpty()) {

                binding.tvTitleError.visibility = View.GONE
                binding.tvDecError.visibility = View.VISIBLE

//                Toast.makeText(this, "Please enter Dec", Toast.LENGTH_SHORT).show()

            }
            else {
                binding.tvTitleError.visibility = View.GONE
                binding.tvDecError.visibility = View.GONE
                if (selectedImages.isNotEmpty()) {
//                    addReviewsViewModel.addReviewsPost(binding.ratingBar.rating.toString(), binding.etComment.text.toString(), user_id, casinoID, type, imageFile!!)
                    submitReview()

                }
                else {
                    Toast.makeText(this, "Please add photo", Toast.LENGTH_SHORT).show()
//                    addReviewsViewModel.addReviewsPost(binding.ratingBar.rating.toString(), binding.etComment.text.toString(), user_id, casinoID, type, imageFile!!)
                }
            }

        }

    }

    private fun initViewss() {
        selectedImagesAdapter = SelectedImagesAdapter(this, selectedImages) { position ->
            // Remove the image when cross icon is clicked
            selectedImages.removeAt(position)
            imageFiles.removeAt(position)
            selectedImagesAdapter.notifyItemRemoved(position)
        }

        binding.recyclerViewSelectedImages.apply {
            layoutManager = LinearLayoutManager(this@AddReviewActivity, LinearLayoutManager.HORIZONTAL, false)
            adapter = selectedImagesAdapter
        }
    }

    private fun initViews() {
        addReviewsViewModel = ViewModelProvider(this)[AddReviewsViewModel::class.java]

        addReviewsViewModel.addReviewsResponse.observe(this) {
            when (it) {
                is BaseResponse.Loading -> {
                    binding.pbProgress.visibility = View.VISIBLE
                }

                is BaseResponse.Success -> {
                    binding.pbProgress.visibility = View.GONE
                    if (it.data!!.statusCode == 200) {
                        Log.e("addRating", "initViews: " + it.data.data)
                        CommonMethods.showToast(this, "Rating Add Success.")
                        finish()


                    } else {
                        binding.pbProgress.visibility = View.GONE
//                        CommonMethods.showToast(this, it.data.message.toString())
                        Log.e("addRating", "initViews: else -> " + it.data.data)

                    }
                }

                is BaseResponse.Error -> {
                    binding.pbProgress.visibility = View.GONE
                    CommonMethods.showToast(this, it.msg.toString())
                    Log.e("addRating", "initViews: Error -> " + it.msg)
                }

                else -> {
                    binding.pbProgress.visibility = View.GONE
                    Log.e("addRating", "initViews last else  -> " + it.toString())

                }
            }

        }

    }


    @RequiresApi(Build.VERSION_CODES.TIRAMISU)
    private fun showImageDialog() {
        askPermissions()

        val dialog: Dialog = Dialog(this)
        val view = MediaDialogBinding.inflate(layoutInflater)
        dialog.requestWindowFeature(Window.FEATURE_NO_TITLE)
        dialog.setContentView(view.root)

        view.linerGallery.setOnClickListener {
            pickMedia.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
            dialog.dismiss()
        }

        view.linerCamera.setOnClickListener {
            checkCameraPermissionAndOpenCamera()

        }

        view.ivClose.setOnClickListener { dialog.dismiss() }
        dialog.show()

    }


    private fun checkCameraPermissionAndOpenCamera() {
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
            != PackageManager.PERMISSION_GRANTED) {
            // Request the camera permission
            ActivityCompat.requestPermissions(this,
                arrayOf(Manifest.permission.CAMERA),
                REQUEST_CAPTURE)
        } else {
            // Permission has already been granted, launch the camera
            openCamera()
        }
    }
    private fun openCamera() {
        val cameraIntent = Intent(MediaStore.ACTION_IMAGE_CAPTURE)
        if (cameraIntent.resolveActivity(packageManager) != null) {
            startActivityForResult(cameraIntent, REQUEST_IMAGE_CAPTURE)
        }
    }

    override fun onRequestPermissionsResult(requestCode: Int, permissions: Array<out String>, grantResults: IntArray) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)
        when (requestCode) {
            REQUEST_CAPTURE -> {
                if ((grantResults.isNotEmpty() && grantResults[0] == PackageManager.PERMISSION_GRANTED)) {
                    // Permission granted, launch the camera
                    openCamera()
                } else {
                    // Permission denied
                    Toast.makeText(this, "Camera permission is required to take pictures.", Toast.LENGTH_SHORT).show()
                }
            }
        }
    }

    // Pick multiple images from the gallery and handle the selection
    private val pickMedia = registerForActivityResult(ActivityResultContracts.PickMultipleVisualMedia()) { uris ->
        if (!uris.isNullOrEmpty()) {
            for (uri in uris) {
                if (CommonMethods.getRealPath(uri, this) != null) {
                    // Real path available, handle the image file
                    getImage(CommonMethods.getRealPath(uri, this), uri)
                } else {
                    // Handle case where real path is not available
                    Glide.with(this).asBitmap().load(uri).diskCacheStrategy(DiskCacheStrategy.ALL)
                        .into(object : CustomTarget<Bitmap?>() {

                            override fun onLoadCleared(@Nullable placeholder: Drawable?) {}
                            override fun onResourceReady(
                                resource: Bitmap,
                                transition: Transition<in Bitmap?>?
                            ) {
                                val file: String = CommonMethods.getRealPath(
                                    Uri.fromFile(
                                        CommonMethods.saveImageToExternalStorage(resource)
                                    ), this@AddReviewActivity
                                )!!

                                getImage(file, Uri.fromFile(CommonMethods.saveImageToExternalStorage(resource)))
                            }
                        })
                }

                // Show checkbox for image preview after selection
                binding.cbPreImage.visibility = View.GONE
            }
        } else {
            // Hide checkbox if no media is selected
            binding.cbPreImage.visibility = View.GONE
        }
    }



    override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
        super.onActivityResult(requestCode, resultCode, data)
        if (requestCode == REQUEST_IMAGE_CAPTURE && resultCode == Activity.RESULT_OK) {
            if (data != null) {
                Log.e("000", "onActivityResult: " + data.extras?.get("data"))
                val imageBitmap = data.extras?.get("data") as Bitmap

                val file: String = CommonMethods.getRealPath(
                    Uri.fromFile(CommonMethods.saveImageToExternalStorage(imageBitmap)),
                    this
                )!!
                getImage(
                    file, Uri.fromFile(CommonMethods.saveImageToExternalStorage(imageBitmap))
                )


            }
        }


    }
    private fun submitReview() {
        val imageParts = selectedImages.map { imagePath ->
            val filePath = RealPathUtil.getRealPath(this, imagePath)
            val file = File(filePath.toString())
            val requestBody = file.asRequestBody("multipart/form-data".toMediaTypeOrNull())
            MultipartBody.Part.createFormData("imageFile[]", file.name, requestBody)


        }

        addReviewsViewModel.addReviewsPost(
            binding.ratingBar.rating.toString(),
            binding.etComment.text.toString(),
            user_id,
            casinoID,
            "images",
            imageParts
        )

        Log.e("TAG_submitReview", "submitReview: user_id -> $user_id , imageParts -> $imageParts")
    }


    object RealPathUtil {
        fun getRealPath(context: Context, uri: Uri): String? {
            return if (Build.VERSION.SDK_INT < Build.VERSION_CODES.Q) {
                getRealPathFromURI(context, uri)
            } else {
                getRealPathFromURIForQ(context, uri)
            }
        }

        private fun getRealPathFromURI(context: Context, uri: Uri): String? {
            var filePath: String? = null
            val projection = arrayOf(MediaStore.Images.Media.DATA)
            val cursor: Cursor? = context.contentResolver.query(uri, projection, null, null, null)
            cursor?.use {
                val columnIndex: Int = it.getColumnIndexOrThrow(MediaStore.Images.Media.DATA)
                it.moveToFirst()
                filePath = it.getString(columnIndex)
            }
            return filePath
        }

        private fun getRealPathFromURIForQ(context: Context, uri: Uri): String? {
            var filePath: String? = null
            try {
                context.contentResolver.query(uri, null, null, null, null)?.use { cursor ->
                    val nameIndex = cursor.getColumnIndex(OpenableColumns.DISPLAY_NAME)
                    cursor.moveToFirst()
                    val fileName = cursor.getString(nameIndex)
                    val file = File(context.cacheDir, fileName)
                    val inputStream = context.contentResolver.openInputStream(uri)
                    file.copyInputStreamToFile(inputStream)
                    filePath = file.absolutePath
                }
            } catch (e: Exception) {
                Log.e("RealPathUtil", "getRealPathFromURIForQ: $e")
            }
            return filePath
        }

        private fun File.copyInputStreamToFile(inputStream: InputStream?) {
            this.outputStream().use { fileOut ->
                inputStream?.copyTo(fileOut)
            }
        }
    }


    fun getImage(filePath: String?, uri: Uri) {

//        val file = File(uri.toString())
//        val profReq = file.asRequestBody("multipart/form-data".toMediaTypeOrNull())
//        val request_image = MultipartBody.Part.createFormData("image", file.name, profReq)
//        uploadImage = request_image
        val file = File(filePath)
        selectedImages.add(uri)
        imageFiles.add(file)
        selectedImagesAdapter.notifyDataSetChanged()

        Log.e("qwsdfghjkl", "sdfghjk  uri ->: " + uri)
//        imageFile = File(uri.toString())
//        Glide.with(this).load(data).error(R.drawable.dummy_profile_image)
//            .into(binding.ivSelectedImage)
//
//        if (uri != null) {
//            binding.cbPreImage.visibility = View.VISIBLE
//        } else {
//            binding.cbPreImage.visibility = View.GONE

//        }

    }

    fun isImageOrVideoFile(filePath: String): Boolean {
        val lowerCaseFilePath = filePath.toLowerCase()
        val contentResolver = this.contentResolver
        val mimeType = contentResolver.getType(Uri.parse(filePath))

        return lowerCaseFilePath.endsWith(".jpg") ||
                lowerCaseFilePath.endsWith(".jpeg") ||
                lowerCaseFilePath.endsWith(".png")||
                mimeType?.startsWith("image/") == true


    }

    @RequiresApi(Build.VERSION_CODES.TIRAMISU)
    fun askPermissions() {
        if (Build.VERSION.SDK_INT <= Build.VERSION_CODES.TIRAMISU) {

            //Android is below 11(R)
            ActivityCompat.requestPermissions(
                this, arrayOf(
                    Manifest.permission.WRITE_EXTERNAL_STORAGE,
                    Manifest.permission.READ_EXTERNAL_STORAGE,
                    Manifest.permission.READ_MEDIA_IMAGES,
                    Manifest.permission.MANAGE_EXTERNAL_STORAGE,
                ), MY_PERMISSIONS_REQUEST_WRITE_EXTERNAL_STORAGE
            )
        }
    }

    override fun onCategoryClick(id: String, name: String) {
        binding.etCasinoName.text = name.toString()
        casinoID = id


    }


}   